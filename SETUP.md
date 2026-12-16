# PHYS 448 / ASTR 448: Computer Setup

**Finish this before Sunday, January 10.** It takes about 45 to 60 minutes, most of it waiting for downloads. Do it somewhere with good internet, not in class.

When you're done, upload a screenshot of your passing setup check (Step 7) to the Canvas assignment "Setup Check." If anything goes wrong, don't wait: email the TA (Michelle Lee, mlee3@unc.edu) or come to the setup help session.

You will install five things:

1. **Git**, which downloads and tracks the course files.
2. **Miniforge**, which installs Python and manages the class's Python packages.
3. **VS Code**, the editor we use for notebooks.
4. A **GitHub account**.
5. The **class environment**, a self-contained set of Python packages built from one file in the course repository.

---

## What you need

- A laptop running **Windows 10 or 11** (64-bit) or **macOS 14 (Sonoma) or newer on an Apple silicon Mac** (M1, M2, M3, ...). Linux also works.
- About **6 GB** of free disk space.

> **Intel Mac?** (Apple menu > About This Mac: if it says "Intel," that's you.) The neural network library we use later in the semester no longer supports Intel Macs. Everything else will work. Email the instructor before the first class and we'll sort out a plan.

---

## Step 1: Install Git

**Mac:** Open the Terminal app and type:

```
git --version
```

If it prints a version number, you're done. If a window pops up asking to install the "command line developer tools," click **Install** and wait for it to finish (this can take 10 minutes or more).

**Windows:** Download Git for Windows from <https://git-scm.com/downloads/win> and run the installer. The default choice on every screen is fine.

---

## Step 2: Install Miniforge

Miniforge is a small installer for Python and the `conda` package manager. Download the installer for your system from <https://github.com/conda-forge/miniforge> (scroll to "Install") and run it with the default options.

> **Already have Anaconda or Miniconda?** You can skip this step and use what you have. Everything below works the same.

Check that it worked:

- **Mac:** Close Terminal completely and open a new window. Type `conda --version`.
- **Windows:** From the Start menu, open **Miniforge Prompt** (not the regular Command Prompt). Type `conda --version`.

It should print a version number. On Windows, **always use Miniforge Prompt** when these instructions say "terminal."

---

## Step 3: Install VS Code

Download and install VS Code from <https://code.visualstudio.com>.

Open VS Code and install two extensions. Click the Extensions icon on the left side (four small squares), search for each name, and click **Install**:

- **Python** (by Microsoft)
- **Jupyter** (by Microsoft)

VS Code already has Git support built in.

---

## Step 4: Make a GitHub account

If you don't have one, sign up at <https://github.com>. A free account is all you need. You'll use it for your final project.

---

## Step 5: Download the course repository

The course files live in a GitHub repository (a "repo"):
<https://github.com/awmann/UNC-MLPhysAstr>

In VS Code:

1. Open the Command Palette with **Shift + Cmd + P** (Mac) or **Shift + Ctrl + P** (Windows).
2. Type **Git: Clone** and select it.
3. Paste the repo address above and press Enter.
4. Pick a folder to put it in (for example, a `PHYS448` folder in your Documents).
5. When VS Code asks whether to open the cloned repository, click **Open**.

---

## Step 6: Build the class environment

The repo contains a file called `environment.yml` that lists every package we'll use this semester. One command installs all of them.

1. Open a terminal **in the repo folder**. The easiest way: in VS Code, choose **Terminal > New Terminal** from the menu. It opens in the repo folder automatically.
   - **Windows:** VS Code's terminal may not know about `conda`. If `conda --version` fails there, open **Miniforge Prompt** instead and `cd` to the repo folder, for example: `cd Documents\PHYS448\UNC-MLPhysAstr`
2. Run:

   ```
   conda env create -f environment.yml
   ```

3. Wait. This downloads about 2 GB and takes 5 to 15 minutes. When it finishes, it prints instructions about `conda activate phys448`. You don't need to run that; VS Code handles it for you.

---

## Step 7: Check that everything works

1. In VS Code's file list, open **`check_setup.ipynb`** (in the top folder of the repo).
2. Click **Select Kernel** in the top right of the notebook, then **Python Environments**, then **phys448**. (If `phys448` isn't listed, see Troubleshooting.)
3. Click **Run All** at the top of the notebook.

The last line should say **"All checks passed."** Take a screenshot showing that line and upload it to Canvas.

---

## Troubleshooting

**`conda: command not found` (Mac) or `'conda' is not recognized` (Windows).**
On a Mac, close and reopen Terminal. On Windows, use Miniforge Prompt, not Command Prompt or PowerShell.

**`phys448` doesn't appear in VS Code's kernel list.**
Make sure Step 6 finished without errors. Then in VS Code, open the Command Palette and run **Developer: Reload Window**, and try again.

**The environment build failed partway through.**
Delete the partial environment with `conda env remove -n phys448`, then run the Step 6 command again. If it fails twice, email the TA with a screenshot of the error.

**Installing an extra package later.**
Inside a notebook, use `%pip install packagename` (with a `%`, not `!`). The `%` version always installs into the notebook's own environment.

---

## Later in the semester: getting updates

New notebooks and data get added to the repo during the semester. At the start of each studio:

1. In VS Code, open the Source Control panel (the branch icon on the left) and click **Sync Changes**, or run `git pull` in the terminal.
2. If we've told you `environment.yml` changed, also run:

   ```
   conda env update -f environment.yml --prune
   ```

**Tip:** Before you edit a studio notebook, save a copy with your own name in the filename (for example `Studio01_ModelingStraightLine_yourname.ipynb`) and work in the copy. That way, pulling updates never conflicts with your work.
