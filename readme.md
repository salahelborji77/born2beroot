*This project has been created as part of the 42 curriculum by <selborji>.*

# Born2BeRoot

## Description

**Born2BeRoot** is a system administration project from the 42 curriculum.  
The goal of this project is to set up a secure Linux server in a virtualized environment while following strict rules related to security, user management, and system configuration.

This project introduces fundamental concepts of system administration such as operating system installation, partitioning, user and group management, security policies, services configuration, and firewall setup.

The system is installed and configured using the **Debian** distribution inside a virtual machine.

## Instructions

### Prerequisites
- VirtualBox
- Debian ISO image
- A terminal and basic knowledge of Linux commands

### Installation

1. Create a new virtual machine in VirtualBox.
2. Attach the Debian ISO image.
3. Allocate the required resources (CPU, RAM, storage).
4. Install Debian using the guided installer.
5. Configure disk partitioning using LVM.
6. Set up hostname, users, and strong password policies.
7. Install only required packages to keep the system minimal.

### Execution / Usage

- Start the virtual machine from VirtualBox.
- Log in using the configured non-root user.
- Use `sudo` to execute administrative commands.
- Connect via SSH if required by the project.

## Project Description and Design Choices

### Operating System Choice: Debian

**Debian** was chosen for this project due to its stability, security, and extensive documentation.

**Pros:**
- High stability and reliability
- Large community support
- Lightweight and suitable for server environments

**Cons:**
- Older package versions compared to rolling-release distributions
- Slower update cycle

### System Configuration Choices

- **Partitioning:**  
  Logical Volume Manager (LVM) was used to manage disk partitions, allowing flexibility and easier resizing.

- **User Management:**  
  - Root account secured  
  - A dedicated user created with sudo privileges  
  - Strong password policy enforced

- **Security Policies:**  
  - **AppArmor** enabled to restrict program capabilities
  - Password expiration and complexity rules applied

- **Services Installed:**  
  - SSH for remote access  
  - No unnecessary services installed to reduce attack surface

- **Firewall:**  
  - **UFW** configured to allow only required ports (e.g., SSH)

### Technology Comparisons

#### Debian vs Rocky Linux
- Debian is community-driven and flexible, with excellent documentation.
- Rocky Linux is enterprise-focused, RHEL-compatible, and uses SELinux by default.

#### AppArmor vs SELinux
- **AppArmor:** Profile-based, easier to configure, used by default on Debian.
- **SELinux:** More complex but more granular, commonly used in enterprise systems.

#### UFW vs firewalld
- **UFW:** Simple, user-friendly, ideal for basic firewall needs.
- **firewalld:** More dynamic and powerful, commonly used with SELinux.

#### VirtualBox vs UTM
- **VirtualBox:** Widely supported, cross-platform, commonly used at 42.
- **UTM:** Optimized for macOS, especially Apple Silicon systems.

## Resources

### Documentation & References
- Debian Official Documentation  
- Born2BeRoot subject PDF  
- Linux Filesystem Hierarchy Standard (FHS)  
- AppArmor Documentation  
- UFW Manual  

### Use of AI Tools

AI tools were used to:
- Help understand system administration concepts
- Assist with comparisons between operating systems and security tools
- Improve documentation clarity and structure

## Additional Notes
  
This README provides an overview; detailed configuration can be verified directly on the virtual machine.
