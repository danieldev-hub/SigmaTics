========================================================================
     SIGMATICS - ENTERPRISE STATISTICAL ANALYSIS PLATFORM
                BETA TESTER DEPLOYMENT & RUN GUIDE
========================================================================

Thank you for participating in the validation phase of Sigmatics—a 
web-based environments layout tailored for descriptive statistics, 
Pearson Product-Moment Correlation, ANOVA, and modern T-Testing suites.

Please execute the following configurations sequentially to launch the 
distributed platform environment across your local workstation and any 
mobile testing environments.

------------------------------------------------------------------------
1. WORKSTATION DEPENDENCIES
------------------------------------------------------------------------
Ensure your test bench is equipped with the following dependencies:
  * Python Runtime Environment (v3.8 or higher)
    -> CRUCIAL: Check "Add Python to PATH" during installation.
  * Integrated Development Environment (Visual Studio Code recommended)
  * Chromium or WebKit Engine Browser (Google Chrome, Edge, Safari)

------------------------------------------------------------------------
2. CORE BACKEND SERVICE DEPLOYMENT (FASTAPI ENGINE)
------------------------------------------------------------------------
The computational engine handles numerical operations asynchronously via
a FastAPI implementation.

  Step 1: Launch VS Code and open the workspace directory ("Website Project").
  Step 2: Initialize a terminal instance (Ctrl + `) or (Terminal > New Terminal).
  Step 3: Verify the directory points to the folder containing 'main.py'. 
          If necessary, re-route via:
          
          cd "Website Project"

  Step 4: Provision required analytical packages using the pip architecture:

          pip install fastapi uvicorn numpy scipy pydantic

  Step 5: Instantiate the network-facing server listener:

          uvicorn main:app --host 0.0.0.0 --port 8000 --reload

  Step 6: Keep this terminal process active. Once the listener reports:
          "INFO: Application startup complete."
          The numerical math engine is open for distributed network parsing.

*FIREWALL SECURITY EXEMPTION:* Upon initializing Step 5, Windows Defender
will issue a security alert. You must manually check BOTH "Private networks"
and "Public networks" and grant application clearance. Failing to authorize 
this will result in terminal connection failures on auxiliary devices.

------------------------------------------------------------------------
3. FRONTEND DEPLOYMENT & CROSS-DEVICE SYNCHRONIZATION
------------------------------------------------------------------------
Advanced interface behaviors—such as automated data summary processing 
and high-resolution Canvas rendering (.png image exports)—rely on an active 
web host structure.

  Step 1: Open the VS Code Extension Workspace (Ctrl + Shift + X).
  Step 2: Locate the "Live Server" extension authored by Ritwick Dey and install.
  Step 3: Open the global VS Code configuration menu (Ctrl + ,).
  Step 4: Query "Live Server Host" and modify the default local pointer 
          from "127.0.0.1" to "Any anywhere (0.0.0.0)".
  Step 5: Right-click "landing_page.html" and select "Open with Live Server", 
          or toggle the "Go Live" status token on the bottom-right bar.

------------------------------------------------------------------------
4. HOW TO EXECUTE REMOTE PLATFORM TESTING (MOBILE PHONE / TABLETS)
------------------------------------------------------------------------
The application framework uses modern dynamic hostname matching, meaning 
calculators can be checked natively from a smartphone layout!

  Step 1: Sync the mobile testing device to the exact same Wi-Fi SSID access 
          point as the primary host computer.
  Step 2: Obtain the workstation's local network coordinates:
          * Windows: Run 'ipconfig' inside a separate cmd prompt. 
            Identify the string labelled "IPv4 Address" (e.g., 192.168.254.104).
  Step 3: Open a secure browser view on the mobile client device and enter 
          the local coordinate pointing directly at the hosted port 5500:
          
          Format URL: http://[Your-Workstation-IP]:5500/landing_page.html
          Example:    http://192.168.254.104:5500/landing_page.html

  Step 4: Populate numeric structures across arrays and verify calculation 
          pushed to the remote host processes flawlessly.

------------------------------------------------------------------------
5. CORE ARCHITECTURAL CONSTRAINTS & QA TESTING TIPS
------------------------------------------------------------------------
  * RESOLUTION MEMORY BUFFER: Long statistical data tables (ANOVA / Pearson) 
    automatically override viewport scaling during photo compilation to ensure 
    no vertical element clipping occurs. 
  * SECURITY CORS LIMITATION: Do not evaluate files by opening them directly 
    from file systems (e.g., file:///C:/...). Browsers impose cross-origin 
    restrictions on canvas operations under standard file system pathways, 
    which disables table downloads. Always load assets via the Live Server pipeline.
========================================================================