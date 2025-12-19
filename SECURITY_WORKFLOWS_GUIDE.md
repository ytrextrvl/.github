# دليل إعداد Workflows الأمنية

> **ملاحظة:** هذه الـ Workflows تحتاج إضافة يدوية بسبب صلاحيات GitHub App

---

## الملفات المطلوبة

### 1. dependency-review.yml

```yaml
name: Dependency Review

on:
  pull_request:
    branches: [main, master]

permissions:
  contents: read
  pull-requests: write

jobs:
  dependency-review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/dependency-review-action@v4
        with:
          fail-on-severity: high
          comment-summary-in-pr: always
```

### 2. secret-scan.yml

```yaml
name: Secret Scan

on:
  pull_request:
    branches: [main, master]

jobs:
  secret-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - name: Scan for secrets
        run: |
          echo "Scanning for secrets..."
          # Add your secret scanning logic here
```

---

## كيفية الإضافة

1. اذهب إلى Settings → Actions → General
2. تأكد من تفعيل "Allow all actions"
3. أضف الملفات يدوياً في `.github/workflows/`

---

## القيود

| القيد | السبب |
|-------|-------|
| لا يمكن إضافة workflows عبر API | صلاحية workflows مطلوبة |
| CodeQL يحتاج Advanced Security | غير متاح في الخطة المجانية |

---

> **آخر تحديث:** 2025-12-20
