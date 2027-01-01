# Docker

Docker is a platform that packages applications and their dependencies into lightweight containers. It helps developers build, share, and run applications consistently across different environments.

## Difference Between VM and Docker

| Virtual Machines (VMs)                                    | Docker Containers                                             |
| --------------------------------------------------------- | ------------------------------------------------------------- |
| Run a full guest operating system on a hypervisor         | Share the host operating system kernel                        |
| Include the OS, libraries, applications, and dependencies | Package applications with required libraries and dependencies |
| Typically use more CPU, memory, and disk space            | More lightweight and efficient                                |
| Boot in minutes                                           | Usually start in seconds                                      |
| Provide stronger isolation                                | Provide process-level isolation                               |
| Work as complete, independent systems                     | Run as isolated processes on the host                         |
| Example: VMware, VirtualBox, Hyper-V                      | Example: Docker, containerd                                   |

Virtual machines virtualize hardware, while Docker virtualizes the operating environment by isolating applications at the process level.

## Common Docker Commands

| Command                                                                    | Description                                                    |
| -------------------------------------------------------------------------- | -------------------------------------------------------------- |
| `docker --version`                                                         | Check the installed Docker version                             |
| `docker pull <image>`                                                      | Download an image from a registry                              |
| `docker images`                                                            | List local images                                              |
| `docker build -t <name> .`                                                 | Build an image from the Dockerfile in the current directory    |
| `docker run -d --name <container> -p <host-port>:<container-port> <image>` | Create and start a container in the background, mapping a port |
| `docker create --name <container> <image>`                                 | Create a container without starting it                         |
| `docker ps`                                                                | List running containers (`docker ps -a` lists all containers)  |
| `docker logs <container>`                                                  | View container logs                                            |
| `docker exec -it <container> sh`                                           | Open a shell in a running container                            |
| `docker stop <container>`                                                  | Stop a running container                                       |
| `docker start <container>`                                                 | Start a stopped container                                      |
| `docker rm <container>`                                                    | Remove a stopped container                                     |
| `docker rmi <image>`                                                       | Remove a local image                                           |

Replace placeholders such as `<image>` and `<container>` with the appropriate image name or container name/ID.
