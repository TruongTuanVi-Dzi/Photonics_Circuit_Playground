# Open-Source Silicon Photonics Design & Simulation Setup Guide (No Lumerical License Required)

This document provides a step-by-step guide to setting up a completely free, open-source Photonic Integrated Circuit (PIC) layout and circuit simulation environment on **Linux (Ubuntu)** using **KLayout**, **SiEPIC-Tools**, and the open-source photonic circuit solver **OPICS** (as a direct alternative to commercial software like *Ansys Lumerical INTERCONNECT*).

## Table of Contents

1. [System Requirements & Prerequisites](#1-system-requirements--prerequisites)

2. [Step 1: Install KLayout and System Python Packages](#2-step-1-install-klayout-and-system-python-packages)

3. [Step 2: Install SiEPIC-Tools and SiEPIC_EBeam_PDK in KLayout](#3-step-2-install-siepic-tools-and-siepic_ebeam_pdk-in-klayout)

4. [Step 3: Install the OPICS Circuit Simulator](#4-step-3-install-the-opics-circuit-simulator)

5. [Step 4: Link Component Models (`opics_ebeam` & CML)](#5-step-4-link-component-models-opics_ebeam--cml)

6. [Step 5: Run a Test Simulation (Mach-Zehnder Interferometer)](#6-step-5-run-a-test-simulation-mach-zehnder-interferometer)

7. [Troubleshooting Common Errors](#7-troubleshooting-common-errors)

## 1. System Requirements & Prerequisites

* **Operating System:** Ubuntu 22.04 / 24.04 LTS or newer (native installation or VirtualBox/VMware VM).

* **Main Layout Editor:** KLayout (version 0.28 or higher; 0.30.0 recommended).

* **Photonic Circuit Solver:** OPICS (Python-based S-parameter circuit simulator).

* **Standard PDK:** `SiEPIC_EBeam_PDK` (standard Silicon Photonics component library for $1550\text{ nm}$ and $1310\text{ nm}$ wavelengths).

## 2. Step 1: Install KLayout and System Python Packages

Modern Ubuntu releases omit `pip` and `tkinter` by default and enforce externally managed Python environments (`PEP 668`). Open **Terminal** and run the following commands to prepare the base environment:

```
# Update system package lists
sudo apt update

# Install KLayout (if not already installed) along with pip, tkinter, and git
sudo apt install -y klayout python3-pip python3-tk git

```

> **Verification:** Run `klayout -v` in Terminal to verify that KLayout is properly installed.

## 3. Step 2: Install SiEPIC-Tools and SiEPIC_EBeam_PDK in KLayout

1. Launch **KLayout** by typing `klayout` in Terminal.

2. From the top menu bar, navigate to **Tools** $\rightarrow$ **Manage Packages** to open the **Salt Package Manager**.

3. Switch to the **Install New Packages** tab, search for, and select the following two packages:

   * **`SiEPIC-Tools`**: Design automation toolkit, layout verification (Functional Verification), and simulation interface.

   * **`SiEPIC_EBeam_PDK`**: Standard component library (waveguides, Y-branches, directional couplers, grating couplers) bundled with S-parameter compact models.

4. Click **Apply** at the bottom right to download and extract both packages into `~/.klayout/salt/`.

5. **Restart KLayout** once installation completes.

> **Important Note:** Upon restarting, if KLayout prompts *"Install package 'dft_phot1x' using pip?"*, click **Yes** (or install it manually in Step 3). **Do NOT** run `pip install SiEPIC` in your external terminal, as it will conflict with the `SiEPIC-Tools` package installed inside KLayout.

## 4. Step 3: Install the OPICS Circuit Simulator

To prevent Python environment mismatches between Ubuntu and KLayout, install the `opics` solver and its scientific dependencies (`scipy`, `matplotlib`, `defusedxml`) directly into `~/.klayout/python` (KLayout's internal Python search path).

Open **Terminal** and execute:

```
mkdir -p ~/.klayout/python

pip install --break-system-packages --target="$HOME/.klayout/python" opics dft_phot1x scipy matplotlib defusedxml

```

* **Flag explanations:**

  * `--break-system-packages`: Bypasses Ubuntu's PEP 668 restriction on installing packages outside a virtual environment.

  * `--target="$HOME/.klayout/python"`: Forces installation directly into KLayout's internal Python directory.

## 5. Step 4: Link Component Models (`opics_ebeam` & CML)

The `SiEPIC_EBeam_PDK` downloaded in Step 2 already includes the `opics_ebeam` library source code and Compact Model Library (**CML**) lookup tables, but KLayout on Linux often fails to locate them automatically. Run the following commands in **Terminal** to create the required symbolic links (symlinks):

### 5.1. Link the `opics_ebeam` Python Library

```
ln -sf "$(find ~/.klayout/salt -type d -name 'opics_ebeam' | head -n 1)" ~/.klayout/python/opics_ebeam

```

### 5.2. Link the CML Source Data (`source_data`)

```
mkdir -p ~/.klayout/CML/EBeam

ln -sf "$(find ~/.klayout/salt -type d -name 'source_data' | grep -i 'ebeam' | head -n 1)" ~/.klayout/CML/EBeam/source_data

```

### 5.3. Verify the Symbolic Links

Run the following verification commands in Terminal:

```
ls -la ~/.klayout/python/opics_ebeam
ls ~/.klayout/CML/EBeam/source_data/gc_source/GC_TE_lookup_table.xml

```

If Terminal lists the `.py` files and confirms `GC_TE_lookup_table.xml` exists (with no `No such file or directory` errors), your configuration is complete.

## 6. Step 5: Run a Test Simulation (Mach-Zehnder Interferometer)

1. Restart **KLayout** from Terminal (`klayout`).

2. Open a built-in example layout via the top menu:
   **SiEPIC** $\rightarrow$ **Example Layouts** $\rightarrow$ **EBeam** $\rightarrow$ **MZI (Mach-Zehnder Interferometer)**.

3. Run the circuit simulator by navigating to:
   **SiEPIC** $\rightarrow$ **Simulation, Circuits** $\rightarrow$ **Circuit Simulation: OPICS**.

4. When the *opt_in selection* dialog pops up, select **`opt_in_TE_1550_device_Example_MZI`** and click **OK**.

5. **Result:** OPICS will compute the circuit's frequency response and automatically launch a local web server (`http://127.0.0.1:xxxxx`) in your default browser (**Firefox**) displaying an interactive transmission spectrum plot.

## 7. Troubleshooting Common Errors

| Error Message | Root Cause | Quick Fix | 
| ----- | ----- | ----- | 
| `AttributeError: 'NoneType' object has no attribute 'findChild'` (missing SiEPIC menu and EBeam library) | Accidentally installed `SiEPIC` via `pip`, overriding KLayout's native package. | Run: `pip uninstall --break-system-packages -y SiEPIC` and restart KLayout. | 
| `Exception: Unable to import the library: opics_ebeam` | `opics_ebeam` directory is not linked into `~/.klayout/python`. | Repeat **Step 4.1**. | 
| `FileNotFoundError: .../.klayout/CML/EBeam/source_data/...` | EBeam CML `source_data` directory is not linked. | Repeat **Step 4.2**. | 
| `Exception: Unable to import the library: opics_ebeam_dream` (when running `Example_MZI2`) | The second example circuit uses proprietary *Dream Photonics Black Box* cells not included in the open PDK. | Delete the *Dream Photonics Black Box Cell* on the layout, press **Instance** (`I`), select the **`EBeam`** library (do not choose `EBeam_Beta`), replace it with standard **`ebeam_y_1550`** or **`ebeam_bdc_te1550`**, and reconnect the waveguides. | 
| `SiEPIC.lumerical.load_api: Lumerical software not found` | Default startup message when commercial Ansys Lumerical tools are not installed on the system. | **Safely ignore this message.** Always select **Circuit Simulation: OPICS** instead of options labeled *Lumerical INTERCONNECT*. | 
