# 1. Git and GitHub
## 1.1 Git 
1. It is a **free tool** on your computer that tracks changes in your files over time (**version control system**).
2. Instead of saving messy copies of your work like project_v1, project_v2, and project_final, Git lets you keep one main project folder and records every change you make.
3. **Time machine for your work:** You can take "snapshots" of your project at any point and roll back to an older version if you make a mistake.
4. **Safe experimenting:-** You can create a separate "branch" to test a new idea without breaking your main project, then merge it back in if it works.
5. **Works offline:-**. Git runs locally on your computer, so you do not need an internet connection to track your changes.
## 1.2 GitHub
1. It is a **cloud-based hosting platform** built around Git. Once you track your project locally with Git, you upload it to GitHub.
2. **Cloud backup**:- Your code is stored safely online, so you can access it from any computer.
3. **Team collaboration**: - Multiple people can download the same project, work on different parts at the same time, and review each other's changes before combining them.
4. **Developer portfolio**:- Many programmers use GitHub to showcase their projects to employers or contribute to free, open-source software.


# 2. Essential Beginner Terms for Git and GitHub

1. **Repository (Repo)**: Your project **folder**, including all its files and the entire history of changes made to them.
2. **Commit**: A saved snapshot of your project at a specific moment in time, along with a short note describing what you changed.
3. **Push**: Uploading your saved commits from your computer up to GitHub.
4. **Pull**: Downloading the latest changes from GitHub down to your computer.
5. **Branch**: **A separate copy of your project** where you can safely build new features **without affecting the main version**.

# 3. Fork vs. Branch vs. Clone

| Term | Where it happens | What it does | Best used when... |
| :--- | :--- | :--- | :--- |
| **Fork** | On GitHub (**cloud**) | Copies **someone else's repo** into **your GitHub account** | You don't have permission to edit the original project |
| **Branch** | **Inside a single repo** | Creates a separate timeline within the **same project** | You are working on **your own repo** or are an approved teammate |
| **Clone** | **From GitHub to your PC** | Downloads a repo onto **your local computer** | You want to edit the files on your machine using Git |

# 4. How/Why Pull request
**A pull request (PR) is a formal request (<ins>GitHub feature</ins> (it is not a command)) on GitHub asking a project's maintainers to review your proposed changes and merge them into the main project.**

**Ex.** When you finish writing new code or fixing a bug on your own separate branch (or your own copy of a project), you open a pull request. Essentially, you are saying: "Here are the changes I made—please review them and 'pull' them into the official codebase."
[![YouTube Video](https://img.shields.io/badge/YouTube-Video-brightgreen)](https://youtu.be/y_2Ex10VbSU?si=eJH1h_USduuZhOEj)

```mermaid
flowchart LR
    %% Styling Definitions
    classDef box fill:#ffffff,stroke:#333333,stroke-width:1.2px,rx:12px,ry:12px,color:#000000,font-weight:bold,font-family:'Segoe UI',Arial,sans-serif;
    classDef disc fill:#9e005d,stroke:#9e005d,stroke-width:1.2px,rx:8px,ry:8px,color:#ffffff,font-weight:bold,font-family:'Segoe UI',Arial,sans-serif;
    classDef dbbox fill:#ffffff,stroke:#7ec8f2,stroke-width:1.5px,rx:0px,ry:0px,color:#2b95d6,font-weight:bold;
    classDef cloudbox fill:#ffffff,stroke:#333333,stroke-width:1.2px,color:#000000,font-weight:bold,font-family:'Segoe UI',Arial,sans-serif;

    %% Orange/Coral Connector Arrows
    linkStyle default stroke:#e05a36,stroke-width:2px;

    %% Left & Center Flow
    DSP["Data Science<br>Project"]:::box --> RG["Requirements<br>Gathering"]:::box
    RG --> DADS["Data<br>Analyst/Data<br>Scientist"]:::box

    DE_LEFT["Domain<br>Expertise/Pro<br>duct Owner"]:::box -.-> RG
    BA["Business<br>Analyst"]:::box -.-> RG

    %% Right Side Discussion & Data Sources Flow
    subgraph RIGHT_FLOW [" "]
        direction TB
        subgraph TOP_RIGHT [" "]
            direction LR
            DISC["Discussion"]:::disc
            DE_RIGHT["Domain<br>Expertise/Pro<br>duct Owner"]:::box
        end

        subgraph SOURCES [" "]
            direction LR
            DB["<div style='padding:8px 18px; text-align:center;'><span style='font-size:28px; color:#2b95d6;'>🗄️📈</span></div>"]:::dbbox
            CLOUD(["Cloud or<br>3<sup>rd</sup> party<br>API'S/IOT"]):::cloudbox
        end

        BDE["Big Data<br>Engineering"]:::box

        DISC --> DB
        DISC --> CLOUD
        DB --> BDE
        CLOUD --> BDE
    end

    %% Hide subgraph frames so it matches the clean canvas look
    style RIGHT_FLOW fill:transparent,stroke:none;
    style TOP_RIGHT fill:transparent,stroke:none;
    style SOURCES fill:transparent,stroke:none;


## 4.1 How Pull request works
1. **Create a branch (or fork)**: You make a safe copy of the project so you do not break the live, working version.
2. **Make and push changes**: You edit the files on your computer, commit your snapshots, and push them up to GitHub.
3. **Open a pull request**: On GitHub, you select your branch and compare it against the main branch, adding a title and description explaining what you changed and why.
4. **Review and discuss**: Teammates or project owners look over your exact line-by-line changes, leave comments, or suggest improvements.
5. **Merge (or close)**: Once everyone approves, the maintainer clicks Merge, combining your work into the main project.

## 4.2 Why Pull request
1. **Prevents broken code**: Changes are double-checked by humans and automated tests before going live.
2. **Makes teamwork organized**: Everyone can see who changed what, discuss ideas right next to the specific lines of code, and keep a clear record of decisions.
3. **Powers open-source contributions**: Even if you do not have permission to edit someone else's repository directly, you can copy it (fork it), make improvements, and submit a pull request for them to accept.

# 5. Cloud
**"The cloud" simply means storing and accessing data, files, and programs over the internet instead of on your computer's local hard drive.**

When something is "in the cloud," it actually lives on massive, powerful computers (called **servers**) located in secure data centers around the world, managed by companies like Microsoft, Google, or Amazon.

## Local vs. Cloud in Everyday Life

| Feature | Local (Your Computer) | The Cloud (Internet) |
| :--- | :--- | :--- |
| **Where files live** | Your laptop's hard drive or phone storage | Remote servers accessed via the internet |
| **Access** | Only on that specific device | From any device with an internet connection |
| **Examples** | Files on your Desktop, local Git folders | GitHub, Google Drive, iCloud, Netflix, Gmail |
| **If your laptop breaks** | Files may be lost forever | Files stay safe and backed up online |

  
## 2. Core Equations
Inline math uses single dollar signs, such as $E_{tx}(k, d)$. Block equations use double dollar signs:

$$E_{tx}(k, d) = E_{elec} \cdot k + \epsilon_{amp} \cdot k \cdot d^2$$


## 4. Diagram
![WSN Architecture](hello.jfif)
## Course Index
* ![Lecture 01: Introduction to WSN](Phto.jfif)
* [Lecture 02: Cluster Routing](unit-1-fundamentals/lecture-02-routing.md)
