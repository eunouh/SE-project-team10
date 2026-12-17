<div dir="rtl" lang="fa">

# فرایند ـ تیم ۱۰ (درمانگاه)

## ۱. نمودار جریان فرایند

<div dir="ltr">

```mermaid
flowchart TD
    CR["Change Request: نامهٔ اداری امضاشده"] --> G1{"G1: Change Gate"}
    G1 -->|"رد"| REJ["بازگشت به مشتری"]
    G1 -->|"پذیرش، میان Sprintها"| PB["Product Backlog"]
    G1 -->|"پذیرش، حین Sprint"| Q["Pending Queue تا Sprint Planning بعدی"]
    Q --> PB
    PB --> REF["Refinement و اولویت‌بندی MoSCoW"]
    REF --> SP["Sprint Planning: Sprint Goal ثابت"]
    SP --> PRED["ثبت پیش‌بینی در predictions"]
    PRED --> DES["Privacy impact assessment و Design"]
    DES --> G2{"G2: Privacy Gate"}
    G2 -->|"رد"| DES
    G2 -->|"تأیید"| BLD["Construction: ایجنت کد و آزمون می‌نویسد"]
    BLD --> G3{"G3: Verification Gate"}
    G3 -->|"رد"| BLD
    G3 -->|"تأیید"| REV["Sprint Review با مشتری"]
    REV --> G4{"G4: Acceptance Gate"}
    G4 -->|"عدم پذیرش"| PB
    G4 -->|"پذیرش با امضا"| DEP["Deployment به محیط pilot"]
    DEP --> RET["Retrospective و به‌روزرسانی AGENTS.md"]
    RET --> PB
```

</div>


## ۲. جدول فعالیت‌ها

| فعالیت | انجام‌دهنده | گیت تأیید انسانی |
|---|---|---|
| ثبت و بررسی Change Request | PM (ایجنت فقط خلاصه و قالب‌بندی می‌کند) | G1: PM وجود نامهٔ امضاشده و ثبت شناسه را تأیید می‌کند |
| Refinement و اولویت‌بندی Backlog | Analyst؛ ایجنت ترتیب پیشنهاد می‌دهد | Analyst و PM ترتیب نهایی را بر پایهٔ معیار «کاهش لغو بدون اطلاع» تأیید می‌کنند |
| Sprint Planning | PM و Analyst (انسان) | PM Sprint Goal را ثبت و قفل می‌کند |
| ثبت پیش‌بینی | انسان | کامیت فایل پیش‌بینی پیش از اجرای ایجنت |
| Privacy impact assessment و Design | ایجنت پیش‌نویس می‌دهد؛ Architect تصمیم می‌گیرد | G2: Architect و در صورت لمس داده پزشکی، مسئول امنیت |
| Construction (کد و آزمون) | ایجنت | Architect دیف (diff) را بازبینی می‌کند |
| Verification | QA؛ ایجنت آزمون پیشنهاد می‌دهد | G3: QA کفایت آزمون‌ها و معیارهای پذیرش را تأیید می‌کند |
| Sprint Review | PM و Analyst با مشتری | G4: امضای پذیرش مشتری |
| Deployment | PM؛ ایجنت راهنما پیش‌نویس می‌کند | چک‌لیست آمادگی استقرار توسط PM تأیید می‌شود |
| Retrospective | تیم؛ ایجنت از لاگ‌ها خلاصه می‌سازد | تیم تغییرات فرایند و AGENTS.md را تصویب می‌کند |

## ۳. گیت‌های انسانی: جای دقیق و خطای مهارشده

| گیت | جای دقیق | خطایی که جلویش را می‌گیرد |
|---|---|---|
| G1: Change Gate | پیش از ورود هر درخواست به Product Backlog | ورود نیازمندی بدون نامه و امضا، که ردگیری‌ناپذیر است و با الزام رسمی سازمان نمی‌خواند |
| G2: Privacy Gate | پس از Design و پیش از آغاز Construction | طراحی یا ذخیره‌ای که داده‌های پزشکی بیمار را بی‌دلیل نگه می‌دارد یا بدون RBAC در دسترس قرار می‌دهد |
| G3: Verification Gate | پس از Construction و پیش از Sprint Review | کد ایجنت که آزمون‌های بی‌معنی دارد، معیار پذیرش را نمی‌پوشاند یا رفتار را جعل می‌کند |
| G4: Acceptance Gate | پایان Sprint Review | تحویل Increment نادرست یا ناخواسته به درمانگاه بدون پذیرش مکتوب |

## ۴. Definition of Done

- [ ] نامهٔ تغییر امضاشده به این مورد پیوند دارد (در صورت وجود تغییر)
- [ ] پیش‌بینی پیش از اجرای ایجنت در `predictions/` کامیت شده است
- [ ] Privacy impact assessment انجام و G2 با مستند ثبت شده است؛ تأیید مسئول امنیت در صورت لمس داده پزشکی
- [ ] داده واقعی بیمار در prompt، مخزن یا آزمون‌ها استفاده نشده است
- [ ] کد و طراحی ایجنت توسط انسان بازبینی و تأیید شده است
- [ ] آزمون‌ها اجرا و موفق‌اند و QA آن‌ها را تأیید کرده است (G3)
- [ ] معیارهای پذیرش یکی‌یکی راستی‌آزمایی شده‌اند
- [ ] RBAC و Audit Log برای قابلیت‌های مرتبط بررسی شده‌اند
- [ ] ماتریس Traceability (نامه ← نیازمندی ← طراحی ← آزمون) به‌روز است
- [ ] استفاده از ایجنت در لاگ ثبت شده است
- [ ] Increment در Sprint Review نمایش داده و با امضای مشتری پذیرفته شده است (G4)
- [ ] چک‌لیست Deployment و راهنمای کاربر آماده است
- [ ] Retrospective انجام و فهرست پرسش‌های باز به‌روز شده است

</div>
