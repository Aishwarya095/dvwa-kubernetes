# Vulnerability Mitigation Strategies & Secure Coding

This document summarizes how each of the three demonstrated DVWA vulnerabilities is fixed at the **application code level** (comparing DVWA's `low.php` vs `impossible.php` implementations inspected directly from the running pod) and reinforced with **defense-in-depth controls**.

---

## 1. Mitigating SQL Injection (SQLi)

### Root Cause in Vulnerable Code (`low.php`)
```php
$id = $_REQUEST['id'];
$query = "SELECT first_name, last_name FROM users WHERE user_id = '$id';";
$result = mysqli_query($GLOBALS["___mysqli_ston"], $query);
```
User input is concatenated directly into SQL syntax, allowing `' OR '1'='1` or `UNION SELECT` to alter the query AST.

### Secure Implementation (`impossible.php`)
```php
checkToken($_REQUEST['user_token'], $_SESSION['session_token'], 'index.php');
$id = $_GET['id'];

if (is_numeric($id)) {
    $id = intval($id);
    $data = $db->prepare('SELECT first_name, last_name FROM users WHERE user_id = (:id) LIMIT 1;');
    $data->bindParam(':id', $id, PDO::PARAM_INT);
    $data->execute();
}
```

### Key Controls
1. **Parameterized Queries / Prepared Statements:** Always separate SQL structure from user-supplied data (`PDO::prepare` / `mysqli_prepare`). The database engine treats bound parameters strictly as literal values, never executable SQL.
2. **Strict Input Validation & Type Casting:** Enforce expected data types (`is_numeric` + `intval` for integer IDs).
3. **Least-Privilege Database Account:** The DVWA DB user (`dvwa`) should only have privileges on the `dvwa` schema—never `SUPER`, `FILE`, or cross-database root access.
4. **Suppress Detailed DB Errors in Production:** Disable `mysqli_error()` / stack-trace reflection so attackers cannot perform error-based enumeration.
5. **Anti-CSRF Tokens:** Prevent forced authenticated requests via `checkToken()`.

---

## 2. Mitigating Cross-Site Scripting (XSS – Reflected)

### Root Cause in Vulnerable Code (`low.php`)
```php
header("X-XSS-Protection: 0");
$html .= '<pre>Hello ' . $_GET['name'] . '</pre>';
```
Raw user input is echoed directly into an HTML `<pre>` context without encoding, so `<script>` or `<img onerror=...>` executes in the victim's browser.

### Secure Implementation (`impossible.php`)
```php
checkToken($_REQUEST['user_token'], $_SESSION['session_token'], 'index.php');
$name = htmlspecialchars($_GET['name']);
$html .= "<pre>Hello {$name}</pre>";
```

### Key Controls
1. **Context-Aware Output Encoding:** Escape `<`, `>`, `&`, `"`, and `'` using `htmlspecialchars($input, ENT_QUOTES | ENT_SUBSTITUTE, 'UTF-8')` before rendering in HTML. Use context-appropriate escaping for attributes, JavaScript strings, or URLs.
2. **Content Security Policy (CSP):** Return a strict `Content-Security-Policy` header (e.g., `default-src 'self'; script-src 'self'; object-src 'none'`) to block inline scripts and `onerror` handlers even if an encoding bug slips through.
3. **Cookie Hardening:** Set `HttpOnly` (prevents `document.cookie` theft via JS), `Secure`, and `SameSite=Lax/Strict` on session cookies. *(Note: DVWA already sets `HttpOnly` and `SameSite=Strict` on `PHPSESSID`, as observed in HTTP headers.)*
4. **Input Validation:** Reject unexpected control characters or length violations early.

---

## 3. Mitigating Unrestricted File Upload

### Root Cause in Vulnerable Code (`low.php`)
```php
$target_path  = DVWA_WEB_PAGE_TO_ROOT . "hackable/uploads/";
$target_path .= basename($_FILES['uploaded']['name']);
move_uploaded_file($_FILES['uploaded']['tmp_name'], $target_path);
```
No extension check, no content/MIME verification, original filename preserved, and stored directly inside the Apache-executed webroot (`/var/www/html/hackable/uploads/`).

### Secure Implementation (`impossible.php`)
```php
if ((strtolower($uploaded_ext) == 'jpg' || strtolower($uploaded_ext) == 'jpeg' || strtolower($uploaded_ext) == 'png') &&
    ($uploaded_size < 100000) &&
    ($uploaded_type == 'image/jpeg' || $uploaded_type == 'image/png') &&
    getimagesize($uploaded_tmp)) {

    $random_name = bin2hex(random_bytes(16)) . '.' . $uploaded_ext;
    // Re-encode image with GD to strip metadata and embedded payloads
    $img = imagecreatefromjpeg($uploaded_tmp); // or imagecreatefrompng
    imagejpeg($img, $temp_file, 100);
}
```

### Key Controls
1. **Strict Extension Allowlist:** Allow only explicitly required extensions (`jpg`, `jpeg`, `png`). Never rely on blocklists (which miss `.phtml`, `.php5`, `.phar`, `.htaccess`).
2. **Content & Magic-Byte Verification + Image Re-encoding:** Validate actual image structure (`getimagesize()`) and re-encode via GD/ImageMagick to strip polyglot payloads or EXIF PHP snippets.
3. **Cryptographic Random Filenames:** Replace user-supplied filenames with `bin2hex(random_bytes(16))` to eliminate path traversal and overwrite risks.
4. **Store Outside Webroot & Disable Script Execution:** Serve uploads from object storage (S3/MinIO) or a non-executable directory with `Content-Disposition: attachment` and Apache/Nginx script execution disabled (`php_flag engine off`).
5. **Size Limits & Malware Scanning:** Enforce `MAX_FILE_SIZE` server-side (not just hidden HTML form fields) and scan uploads asynchronously.
6. **Container & Runtime Defense-in-Depth:** Mount webroot read-only where possible, and use runtime security (e.g., AccuKnox / KubeArmor) to block execution of newly written files or unauthorized PHP/shell processes inside the container.
