# 📋 ជំហានដាក់ TikTok Production Audit (Free `$0` GitHub Pages → Auto 100% KH + UK!)

ឯកសារទាំងអស់ក្នុង Folder `C:\TEPNITEANKH\tiktok_site\` រួចរាល់ **100%** (គ្មាន API Key / Token / Secret សម្ងាត់ណា ១ ឡើយ!)៖
- `index.html` — Website ដើម TepNitean Studio
- `privacy.html` — Privacy Policy (គ្រប់លក្ខខណ្ឌ TikTok Login Kit & Direct Post)
- `terms.html` — Terms of Service
- `app_icon_1024x1024.png` — App Icon ទំហំ 1024×1024 (ទំហំដែល TikTok តម្រូវ!)
- `app_icon_512.png` — Logo សម្រាប់ Website

---

## ជំហានទី ១៖ បង្ហោះ Website ឥតគិតថ្លៃ (`$0`) លើ GitHub Pages (ប្រើពេល ៣ នាទី!)
1. ចូល `https://github.com/new` (បើមិនទាន់មាន Account បង្កើត Free!)
2. **Repository name**: `tepnitean-studio` → ជ្រើស **`Public`** → ចុច **`Create repository`**
3. ចុច **`uploading an existing file`** → អូសឯកសារទាំង ៥ នេះទម្លាក់ចូល៖
   - `index.html`
   - `privacy.html`
   - `terms.html`
   - `app_icon_512.png`
   - `app_icon_1024x1024.png`
   → ចុច **`Commit changes`**
4. ចូល **`Settings` → `Pages`** → ត្រង់ `Branch` រើស **`main`** / **`/ (root)`** → ចុច **`Save`**
5. រង់ចាំ ១–២ នាទី → Refresh → បងនឹងបាន Link ៣ ស្អាតៗ (ប្ដូរ `<USERNAME>` ជាឈ្មោះ GitHub របស់បង)៖
   - **Web/Desktop URL**: `https://<USERNAME>.github.io/tepnitean-studio/`
   - **Privacy Policy URL**: `https://<USERNAME>.github.io/tepnitean-studio/privacy.html`
   - **Terms of Service URL**: `https://<USERNAME>.github.io/tepnitean-studio/terms.html`

> *(ចំណាំ៖ ទំព័រ HTML ឥឡូវដាក់ contact email `tepniteankh@gmail.com` — បើបងចង់ប្ដូរ email ផ្សេង កែ ១ បន្ទាត់មុន Upload!)*

---

## ជំហានទី ២៖ បំពេញផ្ទាំង **Production** លើ `developers.tiktok.com`
1. ចូល App **`TepNitean Studio`** → ប្ដូរ Tab ពី **`Sandbox`** ទៅ **`Production`**
2. **App icon**: Upload `app_icon_1024x1024.png`
3. **App name**: `TepNitean Studio`
4. **Category**: `Entertainment` (ឬ `Productivity / Video`)
5. **Description** (Copy ដាក់ផ្ទាល់ — `<= 120 chars`!):
   ```text
   Desktop tool helping creators localize and publish original short-form drama videos to their TikTok accounts.
   ```
6. **Terms of Service URL**: `https://<USERNAME>.github.io/tepnitean-studio/terms.html`
7. **Privacy Policy URL**: `https://<USERNAME>.github.io/tepnitean-studio/privacy.html`
8. **Platforms**: ធីក **`Desktop`** → **Web/Desktop URL**: `https://<USERNAME>.github.io/tepnitean-studio/`
9. **Products**:
   - **Login Kit** → Desktop Redirect URI: `http://127.0.0.1:8799/tiktok/callback`
   - **Content Posting API** → បើក **`Direct Post`** ON!
10. **Scopes**: បន្ថែមឱ្យគ្រប់ ៣៖ `user.info.basic`, `video.upload`, `video.publish`
11. **Reason for requesting scopes / Explanation** (Copy ដាក់ផ្ទាល់!):
    ```text
    TepNitean Studio is a local desktop video publishing app used by our studio to upload and publish original Khmer and English dubbed short-form drama videos to our own authorized TikTok accounts (TepNitean KH and DramaVault UK). Users sign in via official TikTok OAuth2 PKCE Login Kit, review captions, select privacy levels and interaction settings, and explicitly trigger uploads. All OAuth tokens are encrypted locally via Windows DPAPI and never shared with third parties.
    ```

---

## ជំហានទី ៣៖ ថតវីដេអូ Demo 45 វិនាទី (TikTok តម្រូវ!)
ប្រើ `Win + G` ឬ OBS ថតអេក្រង់ច្បាស់ៗ (MP4 `<= 50 MB`)៖
1. **(0–10s)** បង្ហាញផ្ទាំង **TepNitean Studio** → ចុច **`🔑 Login KH` / `🔑 Login UK`**
2. **(10–22s)** បង្ហាញទំព័រ **TikTok Login / Authorize Popup** (ឃើញឈ្មោះ `TepNitean Studio` + Scopes) → ចុច **`Continue / Authorize`**
3. **(22–38s)** ត្រឡប់មក Studio ឃើញ `Connected` → ជ្រើសវីដេអូ ១ + បង្ហាញ Caption → ចុច **`Upload / Schedule`**
4. **(38–48s)** បង្ហាញសារជោគជ័យ & វីដេអូលេចលើ TikTok App / Inbox ឬ Studio!

---

## ជំហានទី ៤៖ Submit & រង់ចាំ Approve (៣–១៤ ថ្ងៃ!)
- Upload វីដេអូ Demo → ចុច **`Submit for review`**!
- ក្នុងពេលរង់ចាំ កុំភ្លេចចុច **`🔑 Login KH`** លើ Studio ម្ដងដើម្បីឱ្យ **KH** មាន `video.publish` ដូច **UK**!
- ពេល TikTok Email មកថា **Approved ✅** → ប្រាប់ខ្ញុំ ១ ម៉ាត់ → ខ្ញុំបើក **`use_direct_post = True`** ទាំង **KH & UK** → **Auto Direct Post 100%!**
