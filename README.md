# CS5939-Assignment-3
README file explaining how to run the application.

## Step 1: Connect to the University Network
Before running any network commands, your local computer needs a secure pathway past the university's firewall.

- Open your university approved VPN client (Cisco Secure Client).
- Login with your university credentials and confirm you are fully connected.

## Step 2: Open Local Command-Line Terminal
Open the native terminal application on your local computer.

- macOS: Press Cmd + Space, type Terminal, and hit Enter.
- Windows: Press Win + R, type powershell (or cmd), and hit Enter.
- Linux: Press Ctrl + Alt + T to spawn a new shell window.

Your prompt will reflect your local computer's user profile (e.g. user@local-pc: ~$ or C:\Users\username>).

## Step 3: Push the Script to the Remote Server
Before logging into the server, upload the script from your local machine straight into your university home directory:

- scp ~/Desktop/assignment-3.py USERNAME@cs5939-vm01.st-andrews.ac.uk:/home/USERNAME/

Enter your university password when prompted and press Enter.

You will see a progress bar indicating that assignment-3.py has successfully transferred up to the server at 100%.

## Step 4: Log into the Remote VM via SSH

From your local terminal prompt, run the following command to securely bridge into the universtiy cluster:

- ssh USERNAME@cs5939-vm01.st-andrews.ac.uk

The terminal will prompt you for your university account password. Type it and hit Enter.

Your terminal prompt will change to look something like this:

- USERNAME@cs5939-vm01:~ $

## Step 5: Execute the Assignment

Run the script using Python3 on the server:

- python3 assignment-3.py

As the threads process the 14 simulated minutes of data, watch the bottom of your screen. You must wait until you see the following confirmations scroll past before proceeding:

- [SUCCESS] Isolated analysis array generated... (4 times, one for each class).
  
- PROCESS 3 EVALUATION PROFILE LEDGER REPORT (the plaintext precision/recall table).
  
- [SUCCESS] Confusion Matrix Dashboard file generated: '/home/USERNAME/confusion_matrix_dashboard.png'
  
- [SYSTEM] All concurrent threads successfully joined. Pipeline shutdown complete.

Once the script reaches total termination, you will be handed back control of the server prompt (USERNAME@cs5939-vm01: ~$).

## Step 6: Disconnect from the Server

You cannot download files to your local machine while inside an active SSH session on the server. You need to return to your local machine environment.

- exit

Your terminal will say Connection to cs5939-vm01.st-andrews.ac.uk closed and your prompt will revert back to your local computer's username format.

## Step 7: Bulk Download the Dashboards

Noew that your terminal window is talking back to your local computer, run this single scp (secure copy) command to pull all 6 generated.png assets across the VPN straight into your local Downloads folder:

- scp USERNAME@cs5939-vm01.st-andrews.ac.uk:/home/USERNAME/*.png ~/Downloads/

Type your university password one final time when prompted and hit Enter. You will see a file transfer progress list showing all 6 images downloading at 100%.

## Step 8: Verify your Results

Open your computer's native file explorer (Finder on Mac, File Explorer on Windows, or Files on Linux) and look inside your Downloads directory. You should see exactly 6 newly created visual graphs:

- confusion_matrix_dashboard.png

- telemetry_performance_dashboard.png

- telemetry_dashboard_car.png

- telemetry_dashboard_truck.png

- telemetry_dashboard_pedestrian.png

- telemetry_dashboard_traffic_light.png
