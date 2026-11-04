#### What does the program do?
<details open>
<summary><b>Answer</b></summary>

ProxiedHosts is a lightweight local HTTP and HTTPS proxy for applying custom hostname-to-IP mappings without modifying the system hosts file.
</details>

#### What programming language does this use?
<details>
<summary><b>Answer</b></summary>

The program was built using C# in Visual Studio 2026 using .NET 10.
</details>

#### How do I configure popular GO/C-based tools to use ProxiedHosts?
<details>
<summary><b>Answer</b></summary>

The following list of tools use the GO/C-based environment variables further down for their proxy configuration.

* Terraform
* Docker daemon
* kubectl
* curl
* wget
* Git
* Node.js

On Unix-based systems, not every tool will support the uppercase version of the variable, so it's best to set the lowercase version as well. On Windows, it's case insensitive.

**Unix (Linux/macOS):**

```bash
export http_proxy=http://127.0.0.1:8080
export https_proxy=http://127.0.0.1:8080
export no_proxy=localhost,127.0.0.1,::1,.local

export HTTP_PROXY="$http_proxy"
export HTTPS_PROXY="$https_proxy"
export NO_PROXY="$no_proxy"

export NODE_USE_ENV_PROXY=1
```

**Windows (Command Prompt):**

```batch
set HTTP_PROXY=http://127.0.0.1:<YOUR_PORT>
set HTTPS_PROXY=http://127.0.0.1:<YOUR_PORT>
set NO_PROXY=localhost,127.0.0.1,::1,.local

set NODE_USE_ENV_PROXY=1
```

**Windows (PowerShell):**

```powershell
$env:HTTPS_PROXY = "http://127.0.0.1:<YOUR_PORT>"
$env:HTTP_PROXY  = "http://127.0.0.1:<YOUR_PORT>"
$env:NO_PROXY    = "localhost,127.0.0.1,::1,.local"

$env:NODE_USE_ENV_PROXY = "1"
```

**NOTE:** Node.js requires to opt-in to enable the use of these variables with `NODE_USE_ENV_PROXY=1` (or `--use-env-proxy`) for 22.21+. The curl tool deliberately ignores uppercase `HTTP_PROXY` for security reasons, and can alternatively use the `--proxy` and `--noproxy` flags. Finally, it's important to remember that the `NO_PROXY` format isn't standardized, so not all tools will interpret the contents the same.
</details>