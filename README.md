# Phantom.py
#!/usr/bin/env python3
import os
import sys
import subprocess
import time
from colorama import Fore, Style, init

# Initialize colorama
init(autoreset=True)

# --- MODULES ---
# You will create these files later
try:
    from modules.wifi_auditor import WifiAuditor
    from modules.osint import OsintTool
    from modules.phishing import PhishingTool
except ImportError:
    print(f"{Fore.RED}[!] Error: Modules not found. Please make sure 'modules' directory and its files exist.")
    sys.exit(1)

# --- BANNER ---
def show_banner():
    banner = f"""
{Fore.CYAN}
 ██████ ██ ██████  ███████ ███████ ███████     ██████  ██    ██ ███████ ██████  ██ ███████ ███████ 
██      ██ ██   ██ ██      ██      ██          ██    ██ ██    ██ ██      ██   ██ ██ ██      ██      
██      ██ ██████  █████   ███████ █████       ██    ██ ██    ██ █████   ██████  ██ █████   ███████ 
██      ██ ██   ██ ██           ██ ██          ██    ██  ██  ██  ██      ██   ██ ██ ██           ██ 
 ██████ ██ ██   ██ ███████ ███████ ███████     ██████    ████   ███████ ██   ██ ██ ███████ ███████ 
                                                                                                
{Fore.YELLOW}          >> Mobile Pentesting Framework <<          
{Fore.GREEN}          Author: Your GitHub Username
{Style.RESET_ALL}
    """
    print(banner)

# --- MAIN MENU ---
def show_menu():
    menu_options = f"""
{Fore.GREEN}[01]{Style.RESET_ALL} WiFi Auditor
{Fore.GREEN}[02]{Style.RESET_ALL} Network Sniffer (Coming Soon)
{Fore.GREEN}[03]{Style.RESET_ALL} Phishing Toolkit
{Fore.GREEN}[04]{Style.RESET_ALL} OSINT (Information Gathering)
{Fore.GREEN}[05]{Style.RESET_ALL} Update & Upgrade Tools
{Fore.GREEN}[00]{Style.RESET_ALL} Exit
    """
    print(menu_options)

# --- CORE FUNCTIONS ---
def run_command(command):
    """Runs a shell command and prints its output."""
    print(f"{Fore.CYAN}[*] Running: {command}{Style.RESET_ALL}")
    try:
        # Using shell=True can be a security risk if command is from untrusted input.
        # Here, we are building it ourselves, so it's acceptable for this tool.
        output = subprocess.check_output(command, shell=True, stderr=subprocess.STDOUT, text=True)
        print(output)
    except subprocess.CalledProcessError as e:
        print(f"{Fore.RED}[!] Error executing command: {e.output}{Style.RESET_ALL}")
    except FileNotFoundError:
        print(f"{Fore.RED}[!] Command not found: {command.split()[0]}. Is it installed?{Style.RESET_ALL}")


def update_tools():
    """Updates common pentesting tools in Termux."""
    print(f"{Fore.YELLOW}[*] Updating package lists...{Style.RESET_ALL}")
    run_command("pkg update -y")
    print(f"{Fore.YELLOW}[*] Upgrading installed packages...{Style.RESET_ALL}")
    run_command("pkg upgrade -y")
    print(f"{Fore.GREEN}[+] Tools updated successfully!{Style.RESET_ALL}")
    time.sleep(2)


# --- MAIN LOGIC ---
def main():
    show_banner()
    
    wifi_auditor = WifiAuditor()
    osint_tool = OsintTool()
    phishing_tool = PhishingTool()

    while True:
        show_menu()
        choice = input(f"{Fore.BLUE}[?]{Style.RESET_ALL} Select an option: ")

        if choice == '1':
            wifi_auditor.run_menu()
        elif choice == '2':
            print(f"{Fore.YELLOW}[-] Network Sniffer module is under development.{Style.RESET_ALL}")
            time.sleep(2)
        elif choice == '3':
            phishing_tool.run_menu()
        elif choice == '4':
            osint_tool.run_menu()
        elif choice == '5':
            update_tools()
        elif choice == '0':
            print(f"{Fore.RED}[*] Exiting PhantomPwn. Goodbye!{Style.RESET_ALL}")
            sys.exit(0)
        else:
            print(f"{Fore.RED}[!] Invalid option. Please try again.{Style.RESET_ALL}")
            time.sleep(1)

if __name__ == "__main__":
    if os.geteuid() != 0:
        print(f"{Fore.RED}[!] This script requires root privileges to run most of its functions.")
        print(f"{Fore.RED}[!] Please run with 'sudo phantompwn.py' or as root user.{Style.RESET_ALL}")
        # sys.exit(1) # You can choose to exit or continue with limited functions
    main()
