* 🧰 X Cyber Squad – AIOSEO WordPress API Enumerator

* Welcome to the official documentation for the XCS AIOSEO Enumerator, a tool built to scan WordPress sites for exposed AIOSEO plugin API endpoints.
* 🔍 What This Tool Does

* This Bash script scans WordPress sites for:

*     aioseo/v1/* endpoints in /wp-json

*     Public vs Unauthorized vs Blocked endpoints

*     Generates a .txt report with results

* 🚀 How to Use
* 📦 Requirements:

*     Linux (Kali, Parrot, Ubuntu)

*     curl, jq

* 🖥️ Command:

* chmod +x xcs-aioseo-enum.sh
* ./xcs-aioseo-enum.sh https://target-wordpress-site.com

* 📤 Output Format:

*     Result file: xcs_aioseo_results_YYYYMMDD_HHMMSS.txt

*     Response types:

*         ✅ 200 OK (Public)

*         🔒 401 Unauthorized

*         ⛔ 403 Forbidden

*         ❌ 404 Not Found

* 📚 Use Cases:

*     WordPress plugin security testing

*     Digital forensics

*     VAPT

*     OSINT/Recon for bug bounty

* 👨‍💻 Author

_# * Neerav Patel_
_# * Cyber Expert and Forensic Investigator and Crime Investigator_
_# * Project by X Cyber Squad_
