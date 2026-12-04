# DeveloperPortfolio

An academic capstone project for **CS Fundamentals** at **K.R. Mangalam
University, Gurugram, Haryana**. This repository brings together Linux
system documentation, Bash scripting and automation, Git/GitHub
workflows, REST API interaction, and a beginner developer career
portfolio.

## Project Information

  -------------------------------------------------------------------------------------------------------------------
  Field                               Details
  ----------------------------------- -------------------------------------------------------------------------------
  Student                             Shivam Dhiman

  Programme                           B.Tech CSE (AI & ML)

  Course                              CS Fundamentals

  University                          K.R. Mangalam University

  Repository                          [DeveloperPortfolio](https://github.com/shivamdhiman-tech/DeveloperPortfolio)
  -------------------------------------------------------------------------------------------------------------------

## Project Overview

The project is organized into four learning areas:

1.  **Linux system documentation** --- collect system information,
    understand Linux commands and permissions, document command output,
    and practise binary number conversion.
2.  **Shell scripting and automation** --- create Bash scripts for
    system information reporting and timestamped folder backups.
3.  **GitHub and REST API interaction** --- use Git for version control,
    make API requests with `curl` and Python, and inspect JSON data with
    `jq`.
4.  **Developer portfolio and career roadmap** --- prepare a technical
    resume, plan learning goals, maintain GitHub and LinkedIn profiles,
    and publish a portfolio website with GitHub Pages.

## Repository Structure

``` text
DeveloperPortfolio/
├── Linux/
│   ├── system_profile.md
│   ├── commands_log.md
│   ├── commands_output.txt
│   └── system_info.txt
├── ShellScripts/
│   ├── sysinfo.sh
│   ├── backup.sh
│   └── sysinfo_output.txt
├── API/
│   ├── fetch_github.py
│   ├── github_profile.json
│   ├── github_summary.json
│   ├── sample_posts.json
│   └── api_summary.md
├── Portfolio/
│   ├── resume.pdf
│   └── learning_roadmap.md
├── Screenshots/
├── Backups/                 # Generated backup files; keep out of Git
├── index.html               # GitHub Pages portfolio website
├── .gitignore
└── README.md
```

> The exact files in your repository may vary as you complete the
> practical tasks. Keep generated backup archives out of version
> control.

## Tools and Technologies

-   **Operating system:** Ubuntu on WSL2
-   **Shell:** Bash
-   **Programming:** Python
-   **Version control:** Git and GitHub
-   **API tools:** `curl`, `jq`, and Python `urllib`
-   **Web publishing:** HTML and GitHub Pages

## Getting Started

Clone the repository:

``` bash
git clone https://github.com/shivamdhiman-tech/DeveloperPortfolio.git
cd DeveloperPortfolio
```

Make the Bash scripts executable:

``` bash
chmod +x ShellScripts/sysinfo.sh ShellScripts/backup.sh
```

Run the system information script:

``` bash
./ShellScripts/sysinfo.sh
```

Run the backup script by providing a folder path:

``` bash
./ShellScripts/backup.sh ~/DeveloperPortfolio
```

The backup script is designed to create a timestamped `.tar.gz` archive
in:

``` text
~/DeveloperPortfolio_Backups/
```

Run the Python GitHub API script:

``` bash
python3 API/fetch_github.py
```

The API script requests public GitHub profile information and saves the
response and a summary in the `API/` directory.

## Linux Topics Covered

-   System and hardware information using `uname`, `lscpu`, `free`, and
    `lsblk`
-   Disk usage with `df`
-   Process inspection with `ps`
-   File and directory listing with `ls -la`
-   File permissions and executable scripts with `chmod`
-   Output redirection using `>` and `>>`
-   Binary and decimal number representation

## Shell Automation

The capstone includes two Bash automation tasks:

-   **System information report:** gathers system details such as CPU,
    memory, and top CPU-consuming processes.
-   **Folder backup:** validates the supplied folder, creates a
    timestamped compressed archive, checks the result, and records the
    backup operation in a log.

## REST API Interaction

The API section practises retrieving and processing JSON data.

Example GitHub profile request:

``` bash
curl https://api.github.com/users/shivamdhiman-tech
```

Example JSONPlaceholder request:

``` bash
curl https://jsonplaceholder.typicode.com/posts
```

Example using `jq` to extract selected GitHub profile fields:

``` bash
jq '{name: .name, repos: .public_repos, followers: .followers, joined: .created_at}' API/github_profile.json
```

## Developer Portfolio

The `Portfolio/` directory is intended for the technical resume and
semester-wise learning roadmap. The root `index.html` file is intended
to serve as the portfolio website through GitHub Pages.

-   **GitHub:**
    [shivamdhiman-tech](https://github.com/shivamdhiman-tech)
-   **Project repository:**
    [DeveloperPortfolio](https://github.com/shivamdhiman-tech/DeveloperPortfolio)
-   **Portfolio website:** [GitHub
    Pages](https://shivamdhiman-tech.github.io/DeveloperPortfolio)

## Learning Outcomes

Through this capstone, I practise how to:

-   Use Linux commands to inspect and document a computer system.
-   Write Bash scripts using variables, command substitution,
    conditions, exit codes, and file redirection.
-   Create compressed backups and validate script inputs.
-   Track project changes with Git and organize work in a GitHub
    repository.
-   Make REST API requests and work with JSON responses using `curl`,
    Python, and `jq`.
-   Present technical work through a resume, learning roadmap, and
    portfolio website.

## Project Status

This repository is an academic learning project. Before final
submission, verify that all required scripts, output files, screenshots,
personal resume details, API results, Git commit history, and GitHub
Pages deployment are present and up to date. Do not commit private
credentials, access tokens, or `.env` files.

## References

-   [GNU Bash Reference
    Manual](https://www.gnu.org/software/bash/manual/)
-   [GitHub REST API Documentation](https://docs.github.com/en/rest)
-   [jq Manual](https://jqlang.github.io/jq/manual/)
-   [Conventional Commits](https://www.conventionalcommits.org/)
-   [GitHub Pages Documentation](https://docs.github.com/en/pages)
-   [JSONPlaceholder](https://jsonplaceholder.typicode.com/)
