# Docker Support Scripts

This repository contains a collection of Bash scripts I wrote to manage servers running Docker containers. They automate common routine tasks and include an interactive menu that makes Docker easier to use for people with little experience.

- **check-container-status**: Checks that the expected number of containers are connected to a given Docker network and sends an email alert if the count doesn't match.

- **docker-install-centos7**: Installs Docker on CentOS 7 and adds the user to the `docker` group.

- **easy-docker**: Makes working with Docker easier and faster. It speeds up routine tasks such as listing or removing all Docker resources, and provides an interactive terminal menu. It can run in command mode or in interactive mode.

- **tar-backup**: Creates `tar` backups of a working directory, or of selected items, into a backup directory. It rotates old backups at a configurable frequency and can send the backups by email.
