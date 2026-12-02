# Month 1 — Chapter 3: OverlayFS, Whiteouts & `pivot_root`

- **Parent Volume:** [Month 1 Handbook Index](../month-01.md)
- **Mandatory Deliverable:** [ADR-001: Container Runtime & Base Image Selection](../../docs/adr/001-container-runtime-and-base-image.md)

---

## 1. Learning Objectives

By the end of this chapter, you will be able to:

1. **Trace OverlayFS Layer Resolution:** Explain how `containerd` stacks immutable `lowerdir` image layers beneath a writable `upperdir` and `workdir` to present a unified `merged` `/` rootfs.
2. **Diagnose Copy-Up Amplification & Whiteouts:** Explain `ovl_copy_up()` latency/disk penalties when mutating files in `lowerdir`, and how `.wh.<filename>` character devices mask deleted files.
3. **Contrast `pivot_root(2)` vs. `chroot(2)`:** Explain why production OCI runtimes use `pivot_root(2)` + `umount2` rather than escapable `chroot(2)`.
4. **Lock Down Container Root Filesystems:** Combine `read_only: true` with bounded `noexec,nosuid` `tmpfs` mounts to eliminate `upperdir` bloat and runtime payload drops.

---

## 2. Core Concepts & Filesystem Internals

### 2.1 OverlayFS Union Mount Anatomy

An OCI image is an ordered stack of immutable tar archives. `containerd`'s `overlayfs` snapshotter unpacks each layer into content-addressed directories and issues a single Linux VFS mount:

```text
mount -t overlay overlay \
  -o lowerdir=/snaps/3/fs:/snaps/2/fs:/snaps/1/fs,upperdir=/snaps/4/fs,workdir=/snaps/4/work \
  /var/lib/containerd/.../rootfs
```

```mermaid
flowchart TB
  MERGED["Merged View (/) — Mounted via pivot_root inside CLONE_NEWNS"]
  MERGED --> UPPER["upperdir (Per-Container Read-Write: New Files, Copy-Ups, .wh.* Whiteouts)"]
  MERGED --> WORK["workdir (Atomic Kernel Scratch Directory)"]
  MERGED --> LOWER["lowerdir (LayerN : ... : Layer0 — Immutable, Shared Page Cache)"]
```

- **Zero-Duplication Page-Cache Sharing:** When 100 containers run the same `orders-api` image, every container reads the exact same `lowerdir` inodes—sharing **one copy** of the binary's executable text pages in host RAM.
- **`ovl_copy_up()` Write Amplification:** `lowerdir` is strictly read-only. The instant a container opens a `lowerdir` file with `O_WRONLY`, `O_RDWR`, `O_APPEND`, or `chmod`/`chown`, the Linux VFS executes `ovl_copy_up()`: it allocates a new inode in `upperdir`, copies **100% of the file's bytes and extended attributes** from `lowerdir` into `upperdir`, and redirects the file descriptor. Appending 1 line to a 1 GiB log or SQLite file baked into an image silently copies 1 GiB onto `upperdir`!
- **Whiteouts (`.wh.<filename>`) & Opaque Directories:** Deleting `/etc/ssl/test.pem` from `lowerdir` cannot modify the read-only layer. Instead, OverlayFS creates a `0/0` character device named `/etc/ssl/.wh.test.pem` in `upperdir` that hides the lower file from `readdir()` and `stat()`. Replacing a whole directory creates `.wh..wh..opq` (or xattr `trusted.overlay.opaque="y"`), masking all lower entries beneath that directory.

### 2.2 Why `pivot_root(2)` Beats `chroot(2)`

`chroot(2)` only changes the calling process's `/` path pointer without changing the mount table or closing open host directory file descriptors—allowing a root process inside `chroot` to escape by calling `mkdir`/`chroot` repeatedly and climbing out via `..`. **`pivot_root(new_root, put_old)`** swaps the entire root mount inside the container's `CLONE_NEWNS` namespace and immediately calls `umount2(put_old, MNT_DETACH)` so the host root filesystem is completely unreachable from inside the container.

---

## 3. Technology Comparisons & Design Trade-Offs

| Storage Pattern | Persistence Across Restart | Copy-Up Overhead | Security Posture |
| :--- | :--- | :--- | :--- |
| **Writable `upperdir` (Default)** | Lost on container removal | **High** on `lowerdir` mutations | Weak (allows binary tampering/payload drops) |
| **`read_only: true` + `tmpfs` (`noexec`)** | Ephemeral RAM (`sizeLimit`) | **Zero** | **Strongest** for stateless microservices |
| **Bind Mount / CSI Volume** | Persistent | **Zero** (bypasses OverlayFS) | Strong when paired with non-root `fsGroup` |

---

## 4. Best Practices & Anti-Patterns

- **Best Practice:** Set `read_only: true` on every stateless container and mount `tmpfs: ["/tmp:rw,noexec,nosuid,nodev,size=16m"]` for ephemeral locks/sockets. Combine `apt-get install && rm -rf /var/lib/apt/lists/*` inside a **single `RUN`** layer.
- **Anti-Pattern:** Running `rm -rf /tmp/huge-sdk.tar.gz` in a *subsequent* `RUN` instruction—Layer N permanently retains the tarball in `lowerdir` while Layer N+1 merely writes a `.wh.` whiteout!

---

## 5. Hands-On Inspection & OverlayFS Lab

```bash
# 1. Inspect exact OverlayFS LowerDir, UpperDir, WorkDir, and MergedDir for a running container
docker inspect --format '{{json .GraphDriver.Data}}' <container> | python3 -m json.tool

# 2. Verify OverlayFS mount options directly in the host mount table
grep overlay /proc/mounts | head -n 5

# 3. Observe Added (A), Changed (C), and Deleted/Whiteout (D) mutations in upperdir
docker diff <container>

# 4. Inspect per-layer sizes to catch multi-RUN whiteout bloat
docker history --no-trunc <image:tag>
```

---

## 6. Real-World Engineering Scenario: The Multi-`RUN` Secret & Disk-Exhaustion Trap

An engineer writes `RUN curl -o sdk.tar.gz ... && tar -xzf sdk.tar.gz` in Layer 4, followed by `RUN rm sdk.tar.gz` in Layer 5, assuming the final image is small. Meanwhile, the running container writes debug logs into `/var/log/app.log` inside `upperdir`. The resulting image still ships the full 400 MB `sdk.tar.gz` inside Layer 4's `lowerdir`, and after 3 days in production `upperdir` fills `/var/lib/containerd` on the worker node, triggering `DiskPressure=True` pod evictions. **Fix:** Chain download/extract/cleanup in one `RUN` (or multi-stage `COPY --from=`), enforce `read_only: true`, and stream logs to `stdout`/`stderr`.

---

## 7. Practical Exercise

1. Run a writable `alpine:3.20.3` container, delete `/etc/motd` (inherited from `lowerdir`), and inspect `UpperDir` on the host (or via `docker diff`) to observe the `.wh.motd` whiteout.
2. Re-run with `--read-only --tmpfs /tmp:rw,noexec,nosuid,size=16m`, verify writes to `/etc` fail with `Read-only file system`, and verify executing a script inside `/tmp` fails with `Permission denied` due to `noexec`.

---

## 8. Interview Questions & Official References

1. *Why doesn't `RUN rm -rf /var/cache/apk/*` in a separate `Dockerfile` layer reduce image pull size?*
   - **Answer:** Each `RUN` commits an immutable `lowerdir` tarball; a later `RUN` only adds `.wh.*` whiteout markers in a new layer while the earlier layer still ships over the network.
2. *What happens inside the Linux kernel when a container appends 10 bytes to a 500 MB file baked into the base image?*
   - **Answer:** `ovl_copy_up()` synchronously copies all 500 MB from `lowerdir` to `upperdir` before allowing the write, causing disk space doubling and I/O latency spikes.

- Linux Kernel OverlayFS Documentation: <https://docs.kernel.org/filesystems/overlayfs.html>
- Linux `pivot_root(2)` Manual Page: <https://man7.org/linux/man-pages/man2/pivot_root.2.html>
