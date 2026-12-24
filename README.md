\# 🛡️ Malicious Website Blocker



A Python-based desktop application that helps protect users from potentially malicious websites by checking website reputation and blocking suspicious domains.



\## 🚀 Features



\- \*\*Website Blocking:\*\* Block and unblock websites using the Windows hosts file.

\- \*\*VirusTotal Integration:\*\* Check website reputation using the VirusTotal API.

\- \*\*OTP Email Verification:\*\* Verify users through an email OTP before blocking websites.

\- \*\*Bulk URL Processing:\*\* Process multiple website URLs from a file.

\- \*\*IP Detection:\*\* Display public IP information.

\- \*\*User-Friendly Interface:\*\* Tkinter-based GUI with a dark theme.

\- \*\*Theme Toggle:\*\* Switch between available interface themes.



\## 🛠️ Technologies Used



\- Python

\- Tkinter

\- ttkbootstrap

\- VirusTotal API

\- Requests

\- Python-dotenv

\- Windows Hosts File



\## 📋 Prerequisites



\- Windows operating system

\- Python 3.10 or later

\- Internet connection

\- VirusTotal API key

\- Gmail account with an App Password



\## ⚙️ Installation



\*\*1. Clone the repository\*\*



```bash

git clone https://github.com/sunny06540/Malicious\_Website\_Blocker.git

cd Malicious\_Website\_Blocker

```



\*\*2. Install dependencies\*\*



```bash

pip install -r requirements.txt

```



\*\*3. Configure environment variables\*\*



Create a `.env` file in the project directory using `.env.example` as a template.



Add your own credentials:



```env

VT\_API\_KEY=your\_virustotal\_api\_key

SENDER\_EMAIL=your\_sender\_email@gmail.com

EMAIL\_APP\_PASSWORD=your\_gmail\_app\_password

```



Never upload your `.env` file or share your credentials publicly.



\*\*4. Run the application\*\*



Open PowerShell in the project directory and run:



```bash

python s3.py

```



\## ⚠️ Important



Run the application as \*\*Administrator\*\* to block and unblock websites successfully.



The application modifies the Windows hosts file:



`C:\\Windows\\System32\\drivers\\etc\\hosts`



Without administrator privileges, hosts-file modifications may fail.



\## 🔐 Security Notes



\- API keys and email credentials are loaded through environment variables.

\- The `.env` file is excluded from Git using `.gitignore`.

\- Website reputation results should be reviewed before taking action.



\## ⚖️ Disclaimer



This project is developed for educational and cybersecurity awareness purposes. Always verify website reputation before blocking domains.



\## 👨‍💻 Author



Developed as a cybersecurity portfolio project.

