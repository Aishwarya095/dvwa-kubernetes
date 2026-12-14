# DVWA Attack Surface Demonstrations

All demonstrations below were executed **exclusively** inside the isolated local Minikube lab (`http://192.168.49.2:30080`, namespace `dvwa-lab`) using harmless, non-destructive test inputs.

---

## Baseline Verification (Deployment & Login)

1. Database initialization on `/setup.php` succeeded (`Database has been created`, `users` table populated, `Setup successful!`).
   - ![Setup Page](../screenshots/dvwa-deployment/01-setup-page.png)
   - ![Database Initialized](../screenshots/dvwa-deployment/02-database-initialized.png)
2. Logged in at `/login.php` with `admin` / `password` and set **DVWA Security Level** to `low` for vulnerability demonstration.
   - ![Login Page](../screenshots/dvwa-deployment/03-login-page.png)
   - ![DVWA Home](../screenshots/dvwa-deployment/04-dvwa-home.png)
   - ![Security Level Low](../screenshots/dvwa-deployment/05-security-level-low.png)

---

## Attack Surface 1: SQL Injection (SQLi)

### A. Understanding the Vulnerability
- **What is it?** SQL Injection occurs when untrusted user input is concatenated directly into a database query without parameterization or strict sanitization, allowing the input to alter the query's logic.
- **How does it occur?** The application builds a SQL string dynamically (e.g., `"SELECT ... WHERE user_id = '$id';"`), so quotes (`'`) and SQL keywords (`OR`, `UNION`) break out of the data context into SQL command context.
- **Why is it dangerous?** Attackers can bypass filters, dump entire database tables, read password hashes or PII, modify/delete records, or in misconfigured setups write files / execute OS commands.

### B. Practical Execution (Security Level: `low`)
1. **Normal Behavior:** Opened `/vulnerabilities/sqli/` and submitted User ID `1`.
   - Observed result: Single record returned (`First name: admin`, `Surname: admin`).
   - ![SQLi Normal Input](../screenshots/sql-injection/01-sqli-normal-input.png)
2. **Tautology Injection (`' OR '1'='1`):** Submitted `' OR '1'='1` in User ID.
   - Observed result: Query condition became always true, returning **all 5 rows** from `users` (`admin`, `Gordon Brown`, `Hack Me`, `Pablo Picasso`, `Bob Smith`).
   - ![SQLi Tautology All Users](../screenshots/sql-injection/02-sqli-auth-bypass-all-users.png)
3. **UNION-Based Enumeration (`' UNION SELECT user, password FROM users#`):**
   - Observed result: Returned usernames (`admin`, `gordonb`, `1337`, `pablo`, `smithy`) and their stored MD5 hashes from the `users` table.
   - ![SQLi UNION Extract](../screenshots/sql-injection/03-sqli-union-extract.png)

### C. Technical Analysis
- **Vulnerable Component:** `/var/www/html/vulnerabilities/sqli/source/low.php` inside the `dvwa-web` container.
- **What Happens Internally:**
  ```php
  $id = $_REQUEST[ 'id' ];
  $query = "SELECT first_name, last_name FROM users WHERE user_id = '$id';";
  $result = mysqli_query($GLOBALS["___mysqli_ston"], $query);
  ```
  When `$id` is `' OR '1'='1`, MariaDB executes:
  ```sql
  SELECT first_name, last_name FROM users WHERE user_id = '' OR '1'='1';
  ```
  Because `'1'='1'` evaluates to `TRUE` for every row, MariaDB returns the entire table. With `UNION SELECT`, the `#` comments out the trailing `';`, appending a second query's result set to the output.
- **Real-World Impact:** Full customer database exfiltration, authentication bypass, credential theft, and compliance breaches (GDPR/PCI-DSS).

### D. Mitigation (Verified on Security Level: `impossible`)
- Switched DVWA Security to `impossible` (`vulnerabilities/sqli/source/impossible.php`), which enforces anti-CSRF tokens, `is_numeric($id)` + `intval($id)`, and **PDO prepared statements** (`$db->prepare(...); $data->bindParam(':id', $id, PDO::PARAM_INT);`).
- Re-tested `' OR '1'='1`: query returned **zero rows** (injection blocked).
  - ![SQLi Mitigated](../screenshots/sql-injection/04-sqli-impossible-mitigated.png)

---

## Attack Surface 2: Cross-Site Scripting (XSS) – Reflected

### A. Understanding the Vulnerability
- **What is it?** Reflected XSS occurs when user-supplied input from an HTTP request (such as a URL query parameter) is immediately echoed back in the HTML response without proper output encoding.
- **How does it occur?** The server inserts raw input into HTML, causing the victim's browser to parse attacker-controlled tags (`<script>`, `<img onerror=...>`) as executable JavaScript.
- **Why is it dangerous?** JavaScript runs with the victim's origin privileges—enabling session hijacking (if cookies lack `HttpOnly`), credential harvesting via fake DOM overlays, unauthorized actions on the victim's behalf (bypassing CSRF defenses), and malicious redirects.

### B. Practical Execution (Security Level: `low`)
1. **Normal Behavior:** Opened `/vulnerabilities/xss_r/` and entered `AccuKnox Trainee`.
   - Observed result: Rendered `Hello AccuKnox Trainee`.
   - ![XSS Normal Input](../screenshots/xss/01-xss-normal-input.png)
2. **Script Alert Execution (`<script>alert('XSS Demo - AccuKnox DVWA Lab')</script>`):**
   - Observed result: Browser parsed the `<script>` tag and triggered a native JavaScript alert dialog with message `XSS Demo - AccuKnox DVWA Lab`.
   - ![XSS Alert Triggered](../screenshots/xss/02-xss-script-alert-triggered.png)
3. **DOM Manipulation Proof (`<img src=x onerror="...">`):**
   - Submitted a harmless `<img src=x onerror=...>` payload that inserts a visible red banner into `document.body` displaying `document.domain` (`192.168.49.2`).
   - Observed result: Banner rendered directly at the top of the DVWA page, confirming arbitrary client-side JS execution.
   - ![XSS DOM Execution](../screenshots/xss/03-xss-dom-execution.png)

### C. Technical Analysis
- **Vulnerable Component:** `/var/www/html/vulnerabilities/xss_r/source/low.php` inside `dvwa-web`.
- **What Happens Internally:**
  ```php
  header ("X-XSS-Protection: 0");
  $html .= '<pre>Hello ' . $_GET[ 'name' ] . '</pre>';
  ```
  PHP concatenates `$_GET['name']` directly inside `<pre>...</pre>` without HTML entity encoding. The browser's HTML parser treats `<script>` or `onerror=` as executable code rather than plain text.
- **Real-World Impact:** Account takeover, admin action hijacking, keylogging within the web app, and phishing overlays served from a trusted domain.

### D. Mitigation (Verified on Security Level: `impossible`)
- Switched DVWA Security to `impossible` (`vulnerabilities/xss_r/source/impossible.php`), which encodes output using `htmlspecialchars($_GET['name'])` and validates an anti-CSRF token.
- Re-tested `<script>alert('XSS')</script>`: rendered safely as literal text `Hello <script>alert('XSS')</script>` with no script execution.
  - ![XSS Mitigated](../screenshots/xss/04-xss-impossible-mitigated.png)

---

## Attack Surface 3: File Upload Vulnerability

### A. Understanding the Vulnerability
- **What is it?** An unrestricted file upload vulnerability occurs when a web application accepts user-uploaded files without validating file type, extension, content, or storage execution permissions.
- **How does it occur?** The server saves the uploaded file using its original filename directly inside a web-accessible directory served by an interpreter (such as Apache + `mod_php`).
- **Why is it dangerous?** If an attacker uploads an executable server-side script (like `.php`), requesting that file over HTTP triggers **Remote Code Execution (RCE)** inside the application container.

### B. Practical Execution (Security Level: `low`)
1. **Harmless Probe File Created Locally (`/tmp/dvwa_lab_probe.php`):**
   ```php
   <?php echo "<h2>DVWA File Upload Vulnerability Demo (Harmless Probe)</h2><p>PHP Version: " . phpversion() . "</p><p>Container Hostname: " . gethostname() . "</p>"; ?>
   ```
2. **Uploaded File:** Opened `/vulnerabilities/upload/` and uploaded `dvwa_lab_probe.php`.
   - Observed result: DVWA responded `../../hackable/uploads/dvwa_lab_probe.php succesfully uploaded!`.
   - ![File Upload Success](../screenshots/file-upload/01-upload-php-success.png)
3. **Executed Uploaded File:** Navigated to `http://192.168.49.2:30080/hackable/uploads/dvwa_lab_probe.php`.
   - Observed result: Apache/PHP executed the uploaded script inside the Kubernetes Pod and displayed:
     - `PHP Version: 8.6.0`
     - `Container Hostname: dvwa-web-66d96d8f94-nb8bp`
   - ![Uploaded PHP Executed](../screenshots/file-upload/02-uploaded-php-executed.png)
4. *(Cleanup: Removed temporary `/tmp/dvwa_lab_probe.php` and `/var/www/html/hackable/uploads/dvwa_lab_probe.php` from the container after capturing evidence.)*

### C. Technical Analysis
- **Vulnerable Component:** `/var/www/html/vulnerabilities/upload/source/low.php` and Apache serving `/var/www/html/hackable/uploads/`.
- **What Happens Internally:**
  ```php
  $target_path  = DVWA_WEB_PAGE_TO_ROOT . "hackable/uploads/";
  $target_path .= basename( $_FILES[ 'uploaded' ][ 'name' ] );
  move_uploaded_file( $_FILES[ 'uploaded' ][ 'tmp_name' ], $target_path );
  ```
  There is zero validation of extension, MIME type, or file magic bytes, and `hackable/uploads/` is writable by `www-data` (`Yes` on Setup Check) and executable by Apache PHP.
- **Real-World Impact:** Full Remote Code Execution inside the container, lateral movement across cluster services (e.g., querying `dvwa-db-service:3306` using container env vars), or container escape attempts if the Pod is misconfigured.

### D. Mitigation (Verified on Security Level: `impossible`)
- Switched DVWA Security to `impossible` (`vulnerabilities/upload/source/impossible.php`), which enforces:
  1. Anti-CSRF token validation.
  2. Strict allowlist (`jpg`, `jpeg`, `png`), size limit (`< 100000` bytes), `Content-Type` check, and `getimagesize()` check.
  3. Image re-encoding via PHP GD (`imagecreatefromjpeg` / `imagecreatefrompng`) and randomizing filenames via `bin2hex(random_bytes(16))`.
- Re-tested uploading `dvwa_lab_probe.php`: rejected with `"Your image was not uploaded. We can only accept JPEG or PNG images."`.
  - ![File Upload Mitigated](../screenshots/file-upload/03-upload-impossible-mitigated.png)
