import os
import re
import json
import time
import requests
from playwright.sync_api import sync_playwright

# ================= [사용자 설정 구간] =================
DISCORD_WEBHOOK_URL = os.environ.get("DISCORD_WEBHOOK_URL", "")
KONE_AUTH_JSON = os.environ.get("KONE_AUTH_JSON", "")
COMMENT_DELAY = 1440          # 1800초(30분) 간격으로 본문+댓글 재수집
MAX_COMMENT_CHECKS = 6        # 최초 알림 후 30분 간격으로 총 12회 추가 확인 (1:30, 2:00, 2:30)
SKIP_IF_NO_COMMENTS = True    # True: 새 댓글/변동이 없으면 알림 건너뜀
LOGIN_ALERT_COOLDOWN = 21600  # 세션 만료 알림 재발송 대기 시간 (21600초 = 6시간)
TARGET_URL = "https://kone.gg/s/retrogame"
# ======================================================

BASE_DIR = os.path.dirname(os.path.abspath(__file__))
DB_FILE = os.path.join(BASE_DIR, "seen_posts.txt")
PENDING_FILE = os.path.join(BASE_DIR, "pending_comments.json")
ALERT_STATE_FILE = os.path.join(BASE_DIR, "login_alert_state.json")

CATEGORY_TAGS = {
    "공지", "일반", "타임어택", "정보", "질문", "레트로",
    "유틸등 기타자료", "게임추천 및 후기", "hot", "new"
}

def load_pending_comments():
    if not os.path.exists(PENDING_FILE):
        return []
    try:
        with open(PENDING_FILE, "r", encoding="utf-8") as f:
            return json.load(f)
    except Exception as e:
        print(f"⚠️ 예약 목록 불러오기 실패: {e}")
        return []

def save_pending_comments(items):
    try:
        with open(PENDING_FILE, "w", encoding="utf-8") as f:
            json.dump(items, f, ensure_ascii=False, indent=2)
    except Exception as e:
        print(f"⚠️ 예약 목록 저장 실패: {e}")

def get_seen_posts():
    if not os.path.exists(DB_FILE):
        return []
    with open(DB_FILE, "r", encoding="utf-8") as f:
        return [line.strip() for line in f if line.strip()]

def save_seen_posts(post_ids):
    recent_ids = post_ids[-100:]
    with open(DB_FILE, "w", encoding="utf-8") as f:
        f.write("\n".join(recent_ids))

def send_discord_message(embed_title, post_url, content, color=5814783):
    if not DISCORD_WEBHOOK_URL:
        print("❌ DISCORD_WEBHOOK_URL 환경 변수가 설정되지 않았습니다.")
        return
    short_content = content[:3600] + "\n\n...(내용이 길어 이하 생략)" if len(content) > 3600 else content
    payload = {
        "embeds": [
            {
                "title": embed_title,
                "description": f"**🔗 원문 링크:** [게시글 바로가기]({post_url})\n\n{short_content}",
                "color": color
            }
        ]
    }
    res = requests.post(DISCORD_WEBHOOK_URL, json=payload)
    print(f"📨 디스코드 전송 완료 (상태 코드: {res.status_code})")

def check_and_notify_login_expired(page):
    """쿠키가 설정된 상태에서 로그인이 풀렸는지 감지하고 6시간 주기로 경고 알림 전송"""
    if not KONE_AUTH_JSON.strip():
        return False

    current_url = page.url.lower()
    is_expired = page.evaluate("""() => {
        const bodyText = document.body ? document.body.innerText : '';
        const loginLink = document.querySelector('a[href*="/account/signin"], a[href*="/login"]');
        const hasLogoutOrProfile = document.querySelector('a[href*="/u/"], a[href*="/account/settings"], button[aria-label*="프로필"]');
        
        if (loginLink && !hasLogoutOrProfile) return true;
        if (bodyText.includes('로그인이 필요합니다') || bodyText.includes('로그인 후 이용')) return true;
        return false;
    }""")

    if "/account/signin" in current_url or "/login" in current_url:
        is_expired = True

    if is_expired:
        print("🚨 경고: Kone.gg 로그인 세션(쿠키)이 만료되었습니다!")
        last_alert_time = 0
        if os.path.exists(ALERT_STATE_FILE):
            try:
                with open(ALERT_STATE_FILE, "r", encoding="utf-8") as f:
                    last_alert_time = json.load(f).get("last_alert_time", 0)
            except Exception:
                pass

        if time.time() - last_alert_time >= LOGIN_ALERT_COOLDOWN:
            alert_msg = (
                "현재 등록된 `KONE_AUTH_JSON` 로그인 쿠키의 유효기간이 만료되어 비로그인 상태로 전환되었습니다.\n\n"
                "**[해결 방법]**\n"
                "1. PC에서 일반 Edge 디버깅 모드로 접속 후 `save_login.py` 및 `filter_auth.py` 실행\n"
                "2. 생성된 `auth_kone.json` 내용을 복사\n"
                "3. GitHub 저장소 **Settings > Secrets > KONE_AUTH_JSON** 값을 업데이트해 주세요."
            )
            send_discord_message("🚨 [긴급] Kone.gg 로그인 쿠키 만료 알림", "https://kone.gg", alert_msg, 15158332)
            with open(ALERT_STATE_FILE, "w", encoding="utf-8") as f:
                json.dump({"last_alert_time": time.time()}, f)
        else:
            print("⏳ 이미 재로그인 알림을 보냈으므로 쿨타임 동안 중복 알림을 생략합니다.")
        return True
    return False

def block_heavy_resources(route):
    if route.request.resource_type in ["image", "media", "font"]:
        route.abort()
    else:
        route.continue_()

def get_browser_context(playwright):
    browser = playwright.chromium.launch(
        headless=True,
        args=[
            "--disable-blink-features=AutomationControlled",
            "--no-sandbox",
            "--disable-dev-shm-usage",
            "--disable-gpu",
            "--disable-infobars",
            "--window-size=1280,800"
        ]
    )
    
    storage_state = None
    if KONE_AUTH_JSON.strip():
        try:
            storage_state = json.loads(KONE_AUTH_JSON)
            print("🔑 로그인 세션(KONE_AUTH_JSON)이 성공적으로 적용되었습니다.")
        except Exception as e:
            print(f"⚠️ 로그인 세션 파싱 오류 (비로그인으로 진행): {e}")

    context = browser.new_context(
        storage_state=storage_state,
        user_agent="Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Safari/537.36",
        viewport={"width": 1280, "height": 800},
        locale="ko-KR",
        timezone_id="Asia/Seoul"
    )
    context.add_init_script("""
        Object.defineProperty(navigator, 'webdriver', {get: () => undefined});
        Object.defineProperty(navigator, 'languages', {get: () => ['ko-KR', 'ko', 'en-US', 'en']});
        Object.defineProperty(navigator, 'plugins', {get: () => [1, 2, 3, 4, 5]});
    """)
    context.route("**/*", block_heavy_resources)
    return browser, context

def wait_for_cloudflare_pass(page, max_wait_sec=25):
    cf_keywords = ["보안 확인", "잠시만 기다리", "just a moment", "checking your browser", "ray id:", "cloudflare"]
    for _ in range(max_wait_sec):
        try:
            body_text = page.evaluate("() => (document.body ? document.body.innerText : '').toLowerCase()")
            title_text = page.title().lower()
            is_cf = any(kw in body_text or kw in title_text for kw in cf_keywords)
            if not is_cf and len(body_text.strip()) > 50:
                return True
        except Exception:
            pass
        page.wait_for_timeout(1000)
    return False

def extract_clean_title(raw_text):
    lines = [line.strip() for line in raw_text.splitlines() if line.strip()]
    for line in lines:
        if line.lower() not in CATEGORY_TAGS and not line.isdigit():
            return line
    return lines[0] if lines else "제목 없음"

def expand_all_comments(page):
    for _ in range(3):
        clicked_count = page.evaluate(r"""() => {
            let count = 0;
            const buttons = Array.from(document.querySelectorAll('button, [role="button"]'));
            for (const el of buttons) {
                const txt = (el.innerText || '').trim().toLowerCase();
                if (!txt || txt.length > 35) continue;
                if (['접기', '숨기기', 'hide', '취소', 'cancel', '작성', '등록'].some(bad => txt.includes(bad))) continue;
                if (txt === '답글' || txt === 'reply') continue;

                const isExpandBtn = (
                    (txt.includes('답글') && /\d+/.test(txt)) ||
                    (txt.includes('replies') && /\d+/.test(txt)) ||
                    txt.includes('더보기') ||
                    txt.includes('펼치기') ||
                    txt.includes('show more') ||
                    txt.includes('load more')
                );
                if (isExpandBtn) {
                    try { el.click(); count++; } catch (e) {}
                }
            }
            return count;
        }""")
        if clicked_count == 0:
            break
        page.wait_for_timeout(1200)

def extract_post_and_comments(page):
    """성공 여부(bool), 포맷된 텍스트, 디스코드용 본문을 함께 반환"""
    raw_text = page.evaluate("""() => {
        const clone = document.body.cloneNode(true);
        clone.querySelectorAll('nav, aside, header, footer, script, style').forEach(el => el.remove());
        const target = clone.querySelector('article') || clone.querySelector('main') || clone;
        return target.innerText.trim();
    }""")

    cf_block_keywords = [
        "보안 확인", "ray id:", "enable javascript and cookies",
        "checking your browser", "just a moment", "cloudflare"
    ]
    if any(kw in raw_text.lower() for kw in cf_block_keywords):
        return False, "", ""

    for start_marker in ["구독 중\n", "구독하기\n", "Subscribe\n", "Subscribed\n"]:
        if start_marker in raw_text:
            raw_text = raw_text.split(start_marker, 1)[1].strip()

    if "코네콘" in raw_text:
        raw_text = raw_text.split("코네콘", 1)[0].strip()

    if not raw_text or len(raw_text) < 5:
        return False, "", ""

    formatted_text = raw_text
    formatted_text = re.sub(r'\s*(저장\s*모든 이미지 다운로드|저장)\s*', r'\n\n────────────────────\n💬 ', formatted_text)
    formatted_text = re.sub(r'(댓글\s*\d+개)\s*(오래된순|최신순)?\s*(댓글 쓰기)?\s*', r'\1\n\n', formatted_text)
    formatted_text = re.sub(r'\s*답글\s*답글 접기\s*', r'\n', formatted_text)
    formatted_text = re.sub(r'\s*답글\s*', r'\n', formatted_text)
    formatted_text = re.sub(r'\n{3,}', '\n\n', formatted_text).strip()

    discord_body = f"**📄 [본문 및 댓글]**\n```\n{formatted_text}\n```"
    return True, formatted_text, discord_body
