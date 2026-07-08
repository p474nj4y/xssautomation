# 🚀 XSS474 - Automated XSS Recon Pipeline

A simple Bash automation script for **XSS reconnaissance** that chains together multiple popular bug bounty tools to streamline the discovery of potentially vulnerable parameters.

> ⚠️ This project is intended for **authorized security testing only**.

---

## ✨ Features

- 🔍 Enumerates subdomains using **Subfinder**
- 🌐 Discovers additional subdomains with **Assetfinder**
- 🧹 Removes duplicate subdomains
- ✅ Filters live hosts (HTTP 200) using **httpx**
- 🔗 Extracts URLs with parameters using **ParamSpider**
- 💥 Tests parameter reflection using **kxss**

---

## 🛠️ Workflow

```text
Target Domain
      │
      ▼
  Subfinder
      │
      ▼
 Assetfinder
      │
      ▼
 Merge + Remove Duplicates
      │
      ▼
     httpx
      │
      ▼
  Live HTTP URLs
      │
      ▼
 ParamSpider
      │
      ▼
 URLs with Parameters
      │
      ▼
     kxss
      │
      ▼
 Reflected Parameters
```

---

## 📦 Requirements

Install the following tools before running the script.

### Subfinder

```bash
go install -v github.com/projectdiscovery/subfinder/v2/cmd/subfinder@latest
```

### Assetfinder

```bash
go install github.com/tomnomnom/assetfinder@latest
```

### httpx

```bash
go install -v github.com/projectdiscovery/httpx/cmd/httpx@latest
```

### ParamSpider

```bash
git clone https://github.com/devanshbatham/ParamSpider.git
cd ParamSpider
pip3 install -r requirements.txt
```

### kxss

```bash
go install github.com/tomnomnom/hacks/kxss@latest
```

---

## 📂 Output Structure

After execution, the following directory structure is created:

```text
example.com/
├── subfinder-subdomains.txt
├── assetfinder-subdomains.txt
├── subdomains.txt
├── sort.txt
├── 200_urls.txt
└── filtered_urls.txt
```

---

## 🚀 Usage

Make the script executable.

```bash
chmod +x xss474.sh
```

Run it.

```bash
./xss474.sh
```

Enter the target domain when prompted.

```text
Enter the domain: example.com
```

---

## 📋 Pipeline Explanation

| Step | Tool | Purpose |
|------|------|---------|
| 1 | Subfinder | Passive subdomain enumeration |
| 2 | Assetfinder | Additional passive subdomains |
| 3 | sort | Remove duplicate entries |
| 4 | httpx | Find live web servers |
| 5 | ParamSpider | Collect URLs containing parameters |
| 6 | kxss | Identify reflected parameters for XSS testing |

---

## ⚠️ Known Limitations

- Uses hardcoded paths for ParamSpider.
- Assumes all required tools are installed and available in your `PATH`.
- Minimal error handling.
- No progress indicators or logging.
- Currently supports a single target domain per execution.

---

## 💡 Future Improvements

- [ ] Colored terminal output
- [ ] Better error handling
- [ ] Automatic dependency checks
- [ ] Parallel processing
- [ ] Output statistics
- [ ] JSON/CSV report generation
- [ ] Resume interrupted scans
- [ ] Support for multiple domains
- [ ] Docker support

---

## 🤝 Contributing

Pull requests and feature suggestions are welcome. Feel free to open an issue if you encounter a bug or have an enhancement in mind.

---

## 📜 License

This project is licensed under the MIT License.

---

## ⚠️ Disclaimer

This tool is intended **only for legal and authorized security assessments**. The author is not responsible for any misuse or damage caused by this software.

---

⭐ If you found this project useful, consider giving it a star!
