# RankVault-CAPSTONE-yakuni-to-g-ri-CI-CD-bilan-deploy-qilingan-loyiha
Quyida **RankVault** capstone loyihasini **Flask** backend bilan yakunlash, **GitHub Actions** CI/CD (`test.yml` va `deploy.yml`) sozlash, `set -o pipefail` bilan xavfsiz test skripti yozish hamda haqiqiy hostingga deploy qilish tartibi keltirilgan.

---

### Loyiha tuzilmasi

```text
rankvault/
├── .github/
│   └── workflows/
│       ├── test.yml
│       └── deploy.yml
├── scripts/
│   └── run_tests.sh
├── app/
│   ├── __init__.py
│   ├── cache.py
│   ├── notifications.py
│   └── main.py
├── tests/
│   ├── __init__.py
│   └── test_notifications.py
├── requirements.txt
└── Procfile

```

---

### 1. Flask Backend (`app/main.py`) va `requirements.txt`

Talabga muvofiq backend **Flask** asosida yoziladi va `POST /scores` endpointi xabarnoma xizmati xato bersa ham ballni saqlab, `201` status kod qaytaradi.

```python
from __future__ import annotations

from flask import Flask, jsonify, request

from app.cache import RankCache
from app.notifications import notify_top_10_safe

scores_db: dict[str, int] = {}
rank_cache = RankCache()


def recalculate_ranks() -> None:
    """Ballar asosida o'rinlarni (1 = eng yuqori ball) hisoblaydi va keshga yozadi."""
    ordered = sorted(scores_db.items(), key=lambda item: (-item[1], item[0]))
    updated: dict[str, int] = {
        username: idx for idx, (username, _) in enumerate(ordered, start=1)
    }
    rank_cache.clear()
    rank_cache.bulk_update(updated.items())


def create_app() -> Flask:
    app = Flask(__name__)

    @app.get("/health")
    def health() -> tuple:
        return jsonify({"status": "ok"}), 200

    @app.post("/scores")
    def create_score() -> tuple:
        data = request.get_json(silent=True) or {}
        username = data.get("username")
        score = data.get("score")

        if not isinstance(username, str) or not username.strip():
            return jsonify({"error": "Invalid username"}), 400
        if not isinstance(score, int) or isinstance(score, bool) or score < 0:
            return jsonify({"error": "Invalid score"}), 400

        clean_username = username.strip()
        scores_db[clean_username] = score
        recalculate_ranks()

        top_10 = rank_cache.top_n(10)
        notified = notify_top_10_safe(top_10)

        return (
            jsonify(
                {
                    "username": clean_username,
                    "score": score,
                    "rank": rank_cache.get(clean_username),
                    "notified": notified,
                }
            ),
            201,
        )

    return app


app = create_app()

```

`requirements.txt`:

```text
flask==3.1.0
gunicorn==23.0.0
pytest==8.3.4
pytest-cov==6.0.0

```

`Procfile` (Render / Railway / Heroku kabi hostinglar uchun):

```text
web: gunicorn app.main:app

```

---

### 2. Test skripti (`scripts/run_tests.sh`) — `set -o pipefail` bilan

Pipe (`|`) ishlatilganda chap tomondagi buyruq (masalan, `pytest`) xato qaytarsa ham oxirgi buyruq (`tee`) `0` qaytarib xatoni yashirib qo‘ymasligi uchun `set -euo pipefail` ishlatiladi.

```bash
#!/usr/bin/env bash
set -euo pipefail

mkdir -p reports
pytest --cov=app --cov-report=term-missing | tee reports/pytest.log

```

Skriptga bajarish ruxsatini bering:

```bash
chmod +x scripts/run_tests.sh

```

---

### 3. GitHub Actions Workflow fayllari

#### `.github/workflows/test.yml`

Har `push` (va pull request) vaqtida `pytest --cov=app` skript orqali ishga tushiriladi.

```yaml
name: Tests

on:
  push:
    branches: ["**"]
  pull_request:
    branches: ["main"]

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: "pip"

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      - name: Run tests with coverage and pipefail
        shell: bash
        run: |
          set -euo pipefail
          ./scripts/run_tests.sh

```

#### `.github/workflows/deploy.yml`

`deploy` job'i `needs: test` orqali test job'iga bog‘langan. Agar `test` muvaffaqiyatsiz bo‘lsa (yoki bekor qilinsa), `deploy` **avtomatik ravishda o‘tkazib yuboriladi (`skipped`)** va hostingga deploy qilinmaydi.

```yaml
name: Deploy RankVault

on:
  push:
    branches:
      - main

jobs:
  test:
    uses: ./.github/workflows/test.yml

  deploy:
    needs: test
    runs-on: ubuntu-latest
    environment: production

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Trigger hosting deploy webhook
        env:
          DEPLOY_HOOK_URL: ${{ secrets.DEPLOY_HOOK_URL }}
        run: |
          set -euo pipefail
          if [ -z "${DEPLOY_HOOK_URL:-}" ]; then
            echo "DEPLOY_HOOK_URL secret is not set" >&2
            exit 1
          fi
          curl --fail --silent --show-error -X POST "$DEPLOY_HOOK_URL"

```

> **Eslatma:** Agar `needs: test` da reusable workflow (`uses: ./.github/workflows/test.yml`) o‘rniga bevosita `test` job'i yozilsa, `test` job ichidagi `pytest --cov=app` ham aynan shu faylda ko‘rinadi. Quyidagi variant ikkisini bitta faylda jamlaydi:

```yaml
name: CI/CD Pipeline

on:
  push:
    branches:
      - main

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: "pip"

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      - name: Run pytest with coverage
        shell: bash
        run: |
          set -euo pipefail
          ./scripts/run_tests.sh

  deploy:
    needs: test
    runs-on: ubuntu-latest

    steps:
      - name: Deploy Flask app to hosting
        env:
          DEPLOY_HOOK_URL: ${{ secrets.DEPLOY_HOOK_URL }}
        run: |
          set -euo pipefail
          curl --fail --silent --show-error -X POST "$DEPLOY_HOOK_URL"

```

---

### 4. Flask uchun `tests/test_notifications.py` yangilanishi

Flask `test_client()` orqali `POST /scores` chaqirilganda `notify_top_10_safe` (yoki `send_top_10_notification`) `TimeoutError` / `RuntimeError` qaytarsa ham `201` status kod va saqlangan ball tekshiriladi:

```python
from unittest.mock import patch
import pytest

from app import main


@pytest.fixture(autouse=True)
def reset_state() -> None:
    main.scores_db.clear()
    main.rank_cache.clear()


@patch(
    "app.notifications.send_top_10_notification",
    side_effect=TimeoutError("Gateway timeout"),
)
def test_post_scores_returns_201_when_notification_times_out(mock_send) -> None:
    app = main.create_app()
    client = app.test_client()

    resp = client.post("/scores", json={"username": "madina", "score": 500})

    assert resp.status_code == 201
    data = resp.get_json()
    assert data["username"] == "madina"
    assert data["score"] == 500
    assert data["rank"] == 1
    assert data["notified"] is False
    assert main.scores_db["madina"] == 500
    assert main.rank_cache.get("madina") == 1
    mock_send.assert_called_once_with([("madina", 1)])

```

---

### 5. Qo‘lda tekshiruv va hostingga deploy qilish

1. **Ataylab bitta testni buzish (CI "qizil" bo‘lishini tekshirish):**
* `tests/test_notifications.py` ichidagi bitta assertionni vaqtincha o‘zgartiring (masalan, `assert result is True` o‘rniga `assert result is False` yozing).
* `git add . && git commit -m "test: intentionally break test to verify CI blocks deploy" && git push origin main`.
* GitHub **Actions** bo‘limida:
* `test` job **qizil (failed)** holatda tugaydi.
* `deploy` job **ishga tushmaydi (`Skipped`)**.


* Tekshiruvdan so‘ng testni asl holatiga qaytaring va `main` ga push qiling (`test` yashil bo‘lib, `deploy` ishga tushadi).


2. **Flask backendni haqiqiy hostingga ishga tushirish:**
* Masalan, **Render** (`Web Service`, Build: `pip install -r requirements.txt`, Start: `gunicorn app.main:app`) yoki **Railway** / **PythonAnywhere** da servis yarating va GitHub repo'ni ulang.
* Hosting bergan **Deploy Hook URL** ni GitHub repo'dagi `Settings -> Secrets and variables -> Actions -> New repository secret` ichiga `DEPLOY_HOOK_URL` nomi bilan saqlang.
* Deploy tugagach, jonli URL orqali `/health` va `POST /scores` (`201`) ishlayotganini tekshiring.


3. **Topshirish (Submission):**
* Yakuniy topshirish uchun faqat GitHub repository havolasini yuboring (masalan, `[https://github.com/](https://github.com/)<username>/rankvault`).
* Step 1: Create the Web Service on RenderGo to the Render Dashboard and click New -> Web Service.Connect your GitHub account and select your RankVault repository.Configure the service settings:Name: rankvault (determines your *.onrender.com URL)Branch: mainLanguage / Runtime: PythonBuild Command: pip install -r requirements.txtStart Command: gunicorn app.main:appSelect your instance plan (for example, Free for testing/capstone or Starter/higher for always-on production) and click Deploy web service.Once the initial build finishes, open your service URL and verify /health returns {"status": "ok"}.Step 2: Copy the Deploy Hook URL from RenderOpen your service in the Render Dashboard.Go to Settings -> Deploy -> Deploy Hook.Copy the secret Deploy Hook URL ([https://api.render.com/deploy/srv-](https://api.render.com/deploy/srv-)...). Treat this URL like a password—anyone who has it can trigger a deploy.Tip on Auto-Deploy: If you want GitHub Actions to be the sole trigger for deploys (rather than Render auto-deploying the instant you push before tests finish), check your service's Auto-Deploy setting in Render and disable it if desired.Step 3: Add DEPLOY_HOOK_URL as a GitHub Actions SecretOpen your repository on GitHub.Navigate to Settings -> Secrets and variables -> Actions.Click New repository secret.Set:Name: DEPLOY_HOOK_URLSecret: paste the Render Deploy Hook URL from Step 2.Click Add secret.Step 4: Configure GitHub Actions (test.yml and deploy.yml)Make sure scripts/run_tests.sh uses set -euo pipefail so a failing pytest command is never masked by a downstream pipe command (tee):Bash#!/usr/bin/env bash
set -euo pipefail

mkdir -p reports
pytest --cov=app --cov-report=term-missing | tee reports/pytest.log
.github/workflows/test.yml (runs on every push)name: Tests

on:
  push:
    branches: ["**"]
  pull_request:
    branches: ["main"]

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: "pip"

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      - name: Run pytest with coverage
        shell: bash
        run: |
          set -euo pipefail
          ./scripts/run_tests.sh
.github/workflows/deploy.yml (gated by needs: test)name: Deploy

on:
  push:
    branches:
      - main

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: "pip"

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      - name: Run pytest with coverage
        shell: bash
        run: |
          set -euo pipefail
          ./scripts/run_tests.sh

  deploy:
    needs: test
    runs-on: ubuntu-latest

    steps:
      - name: Trigger Render deploy hook
        env:
          DEPLOY_HOOK_URL: ${{ secrets.DEPLOY_HOOK_URL }}
        run: |
          set -euo pipefail
          if [ -z "${DEPLOY_HOOK_URL:-}" ]; then
            echo "DEPLOY_HOOK_URL is missing" >&2
            exit 1
          fi
          curl --fail --silent --show-error -X POST "$DEPLOY_HOOK_URL"
Because deploy specifies needs: test, GitHub Actions automatically skips deploy whenever test fails.Step 5: Verify Both Paths (Failing Test vs. Passing Test)Test the failure guard:Temporarily break an assertion in tests/test_notifications.py.Commit and push to main.Confirm in the Actions tab that test fails (red) and deploy is Skipped—no deploy hook request is sent.Restore and verify live deployment:Fix the broken test, commit, and push to main.Confirm test passes (green), deploy runs and calls DEPLOY_HOOK_URL, and your live Render URL responds to GET /health and POST /scores (201).
wiring DEPLOY_HOOK_URL into GitHub Actions so deploys only run after tests pass.

Step 1: Create the Web Service on Render
Go to the Render Dashboard and click New -> Web Service.   
Render

Connect your GitHub account and select your RankVault repository.   
Render

Configure the service settings:

Name: rankvault (determines your *.onrender.com URL)

Branch: main   
Kuberns

Language / Runtime: Python   
Kuberns

Build Command: pip install -r requirements.txt   
Render

Start Command: gunicorn app.main:app   
Render

Select your instance plan (for example, Free for testing/capstone or Starter/higher for always-on production) and click Deploy web service.   
Render

Once the initial build finishes, open your service URL and verify /health returns {"status": "ok"}.

Step 2: Copy the Deploy Hook URL from Render
Open your service in the Render Dashboard.

Go to Settings -> Deploy -> Deploy Hook.   
Render

Copy the secret Deploy Hook URL ([https://api.render.com/deploy/srv-](https://api.render.com/deploy/srv-)...). Treat this URL like a password—anyone who has it can trigger a deploy.   
Render

Tip on Auto-Deploy: If you want GitHub Actions to be the sole trigger for deploys (rather than Render auto-deploying the instant you push before tests finish), check your service's Auto-Deploy setting in Render and disable it if desired.

Step 3: Add DEPLOY_HOOK_URL as a GitHub Actions Secret
Open your repository on GitHub.

Navigate to Settings -> Secrets and variables -> Actions.   
Render

Click New repository secret.

Set:

Name: DEPLOY_HOOK_URL

Secret: paste the Render Deploy Hook URL from Step 2.   
Render

Click Add secret.

Step 4: Configure GitHub Actions (test.yml and deploy.yml)
Make sure scripts/run_tests.sh uses set -euo pipefail so a failing pytest command is never masked by a downstream pipe command (tee):

Bash
#!/usr/bin/env bash
set -euo pipefail

mkdir -p reports
pytest --cov=app --cov-report=term-missing | tee reports/pytest.log
.github/workflows/test.yml (runs on every push)
YAML

Tree

Code
name
:
Tests

Copy path

on
:

Copy path

push
:

Copy path

branches
:
1 item

Copy path

pull_request
:

Copy path

branches
:
1 item

Copy path

jobs
:

Copy path

test
:

Copy path
runs-on
:
ubuntu-latest

Copy path

steps
:
4 items

Copy path
.github/workflows/deploy.yml (gated by needs: test)
YAML

Tree

Code
name
:
Deploy

Copy path

on
:

Copy path

push
:

Copy path

branches
:
1 item

Copy path

jobs
:

Copy path

test
:

Copy path
runs-on
:
ubuntu-latest

Copy path

steps
:
4 items

Copy path

deploy
:

Copy path
needs
:
test

Copy path
runs-on
:
ubuntu-latest

Copy path

steps
:
1 item

Copy path
Because deploy specifies needs: test, GitHub Actions automatically skips deploy whenever test fails.

Step 5: Verify Both Paths (Failing Test vs. Passing Test)
Test the failure guard:

Temporarily break an assertion in tests/test_notifications.py.

Commit and push to main.

Confirm in the Actions tab that test fails (red) and deploy is Skipped—no deploy hook request is sent.

Restore and verify live deployment:

Fix the broken test, commit, and push to main.

Confirm test passes (green), deploy runs and calls DEPLOY_HOOK_URL, and your live Render URL responds to GET /health and POST /scores (201).   
Render

Want me to add a live smoke-test step after deploy?

Yes
1. Batafsil README.md
Quyidagi README.md fayli arxitektura, O(1) kesh, POST /scores endpointi, GitHub Actions (test.yml va deploy.yml), set -euo pipefail va Render deploy jarayonini qamrab oladi:

Markdown
# RankVault

RankVault — foydalanuvchi reytinglarini boshqarish, `O(1)` tezkor keshlash, xavfsiz xabarnomalar yuborish va GitHub Actions + Render orqali avtomatlashtirilgan CI/CD deploy jarayoniga ega Flask backend ilovasi.

## Loyiha tuzilmasi

```text
rankvault/
├── .github/
│   └── workflows/
│       ├── test.yml
│       └── deploy.yml
├── scripts/
│   └── run_tests.sh
├── app/
│   ├── __init__.py
│   ├── cache.py
│   ├── notifications.py
│   └── main.py
├── tests/
│   ├── __init__.py
│   ├── test_notifications.py
│   └── test_scores_and_cache.py
├── requirements.txt
├── Procfile
└── README.md
Asosiy komponentlar
app/cache.py (RankCache): Python dict asosida username -> rank xaritasini o‘rtacha O(1) vaqtda o‘qish (get), yozish/yangilash (set), o‘chirish (delete) va eng yuqori n ta o‘rinni olish (top_n) imkonini beradi.

app/notifications.py (notify_top_10_safe): Tashqi xabar xizmatini (send_top_10_notification) try / except blokida chaqiradi. TimeoutError yoki boshqa xatolik yuz bersa ham istisnoni tashqariga chiqarmasdan False qaytaradi.

app/main.py (Flask API):

GET /health — servis holatini tekshiradi (200 OK).

POST /scores — foydalanuvchi ballini saqlaydi, reytinglarni qayta hisoblaydi, keshni yangilaydi, notify_top_10_safe() ni chaqiradi va xabarnoma xizmati xato bersa ham ballni saqlab 201 Created qaytaradi.

Lokal ishga tushirish va testlar
Bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# Testlarni pipefail bilan ishga tushirish
./scripts/run_tests.sh

# Flask serverni ishga tushirish
flask --app app.main:app run --reload
CI/CD pipeline (GitHub Actions)
.github/workflows/test.yml: Har push va pull_request da ./scripts/run_tests.sh orqali pytest --cov=app ni ishga tushiradi.

scripts/run_tests.sh: set -euo pipefail ishlatadi, shuning uchun pytest xato qaytarsa, tee ortidan ham pipeline chiqish kodi 0 bo‘lib qolmaydi.

.github/workflows/deploy.yml: deploy job needs: test ga bog‘langan. Agar test muvaffaqiyatsiz bo‘lsa, deploy ishga tushmaydi (skipped).

Render hostingga deploy qilish
Render dashboardda Web Service yarating (Build Command: pip install -r requirements.txt, Start Command: gunicorn app.main:app).

Render servis sozlamalaridan Deploy Hook URL ni oling va GitHub repository Secrets bo‘limiga DEPLOY_HOOK_URL nomi bilan qo‘shing.

Ixtiyoriy smoke-test uchun live manzilni RENDER_APP_URL secret sifatida saqlang.

main branchga push qiling — testlar o‘tgach deploy job Render webhook'ini chaqiradi.


---

### 2. Qo‘shimcha testlar (`tests/test_scores_and_cache.py`)

Endpoint validatsiyasi, reyting tartibi va `RankCache` chekka holatlarini qamrab olish uchun alohida test fayli:

```python
from __future__ import annotations

import pytest

from app import main
from app.cache import RankCache


@pytest.fixture(autouse=True)
def clean_state() -> None:
    main.scores_db.clear()
    main.rank_cache.clear()


def test_rank_cache_top_n_and_clear() -> None:
    cache = RankCache({"user_c": 3, "user_a": 1, "user_b": 2})
    assert cache.top_n(2) == [("user_a", 1), ("user_b", 2)]
    assert cache.top_n(0) == []
    assert len(cache) == 3

    cache.clear()
    assert len(cache) == 0
    assert "user_a" not in cache


def test_post_scores_recalculates_ranks_properly() -> None:
    app = main.create_app()
    client = app.test_client()

    r1 = client.post("/scores", json={"username": "ali", "score": 100})
    assert r1.status_code == 201
    assert r1.get_json()["rank"] == 1

    r2 = client.post("/scores", json={"username": "vali", "score": 200})
    assert r2.status_code == 201
    assert r2.get_json()["rank"] == 1
    assert main.rank_cache.get("ali") == 2


def test_post_scores_rejects_invalid_payload() -> None:
    app = main.create_app()
    client = app.test_client()

    bad_score = client.post("/scores", json={"username": "ali", "score": -10})
    assert bad_score.status_code == 400

    bad_user = client.post("/scores", json={"username": "   ", "score": 50})
    assert bad_user.status_code == 400
3. Mantiqiy commitlar oqimi (git tarixni boyitish uchun)
Keyingi o‘zgarishlarni bitta katta commitga emas, har bir vazifani alohida commit qilib yuboring:

Bash
git add app/cache.py
git commit -m "feat(cache): implement O(1) RankCache using dict"

git add app/notifications.py
git commit -m "feat(notifications): add fault-tolerant notify_top_10_safe wrapper"

git add app/main.py requirements.txt Procfile
git commit -m "feat(api): add Flask /health and POST /scores endpoints"

git add tests/test_notifications.py tests/test_scores_and_cache.py
git commit -m "test: add unit and integration tests including failure cases"

git add scripts/run_tests.sh .github/workflows/test.yml .github/workflows/deploy.yml
git commit -m "ci: configure pytest coverage, pipefail, and gated deploy workflow"

git add README.md
git commit -m "docs: document architecture, CI/CD guardrails, and Render deploy"

git push origin main
