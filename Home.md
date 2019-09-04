# Welcome to the picoCTF wiki!
This project is currently under active development and changes frequently. Please report any inconsistencies you find in our documentation so we may rectify quickly to help other people interested in this project.

This wiki mainly provides information on creating cyber-security related CTF challenges and hosting them using the picoCTF platform. [WIP:ltj] [adding your own challenges](Adding-Your-Own-Content).

## picoCTF platform Overview

The picoCTF platform has two main components: the shell servers and the web server.

## Shell Servers

The shell servers are responsible for hosting problems and providing a shell for competitors. The problem
files and services will be available on this server only. A competition can be configured to have multiple
shell servers, each hosting their own copy of the problem instances, in order to distribute user load. The `shell_manager` utility is used to configure these servers.

If the shell servers are provisioned using the provided Ansible playbooks, a web shell will also be installed, allowing users to connect via SSH from the website. The shell server is set up to authenticate users
using the same credentials as the web server.

## Web Server

The web server is responsible for running the web site and storing competition data. Here the
administrator can manage the problems and competition settings and monitor the progress of the
competitors.

The problems are loaded into the web server on the Shell Servers tab of the administrator page.
