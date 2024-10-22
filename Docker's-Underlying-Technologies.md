# Underlying Technologies in Docker

Docker abstracts underlying infrastructure and provides users with a standardised way to package and deploy their software. Docker uses `runC` as its container runtime for secure, efficient and fast containerisation on Linux and Windows.

## Features used by Docker

### Linux Namespaces

Namespaces are a feature of the Linux kernel designed for abstracting system resources and making it appear to processes that they have their own isolated instances of the global resource.

Processes within the same namespace share changes to global resources, but these are invisible to other processes. This is a key feature required for containerisation.

![Namespaces Image from NGINX Blog](https://nginxblog-8de1046ff5a84f2c-endpoint.azureedge.net/blobnginxbloga72cde487e/wp-content/uploads/2022/07/Namespaces-cgroups_PID-namespaces.png)

### Control Groups

Docker uses `cgroups` (Control Groups) to limit, isolate and account for the host's resource usage. `cgroups` give Docker's `runC` runtime fine-grained control over allocating, monitoring and managing hardware resources between containers.

![Cgroups Image from NGINX Blog](https://nginxblog-8de1046ff5a84f2c-endpoint.azureedge.net/blobnginxbloga72cde487e/wp-content/uploads/2022/07/Namespaces-cgroups_resource-limits.png)

*Images by [NGINX](https://blog.nginx.org), from ["What are Namespaces and Cgroups and How Do They Work?"](https://blog.nginx.org/blog/what-are-namespaces-cgroups-how-do-they-work), published by NGINX Blog.*

### OverlayFS

Docker uses OverlayFS to manage the file system of its containers. As container images are immutable artifacts, Docker creates a new R/W layer for managing and isolating the container from the host and other containers.

This provides:

- Better security between host and containers
- Smaller image size since multiple containers can share the same base image.
- Easier to update images/containers, since the layers are separate.

![How Containers Work: OverlayFS Comic by Julia Evans](https://jvns.ca/images/overlay.jpeg)

*Comic by [Julia Evans](https://jvns.ca), from ["How Containers Work: OverlayFS"](https://jvns.ca/blog/2019/11/18/how-containers-work--overlayfs/), November 18, 2019.*


## Further Reading

- [Linux Namespaces](https://docs.docker.com/engine/security/userns-remap/)

- [Control Groups](https://www.kernel.org/doc/Documentation/cgroup-v1/cgroups.txt)

- [OverlayFS Driver](https://docs.docker.com/engine/storage/drivers/overlayfs-driver/)
