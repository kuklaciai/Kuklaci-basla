# Kurulum (Windows)

## En kolay yol

Terminal istemiyorsan resmi masaüstü uygulamasını kur: [Claude](https://claude.com/download) , [ChatGPT](https://chatgpt.com/download) veya Gemini kullanan [Antigravity](https://antigravity.google/). Hesabınla giriş yap. Antigravity'nin ücretsiz planı da var.

## Terminal yolu

Başlat menüsüne "PowerShell" yaz ve aç. Komutları sırayla çalıştır:

```powershell
winget install OpenJS.NodeJS.LTS
winget install Git.Git
```

PowerShell'i kapatıp yeniden aç. Sonra aboneliğine göre **birini** kur:

```powershell
npm install -g @anthropic-ai/claude-code
```

```powershell
npm install -g @openai/codex
```

```powershell
winget install Google.AntigravityCLI
```

Eski eğitimlerdeki Gemini CLI, kişisel Google hesaplarında 18 Haziran 2026'da yerini Antigravity CLI'a bıraktı.

Boş bir klasör aç ve içinde başlat:

```powershell
mkdir ilk-proje
cd ilk-proje
claude
```

Codex kullanıyorsan son satıra `codex`, Antigravity kullanıyorsan `agy` yaz. Açılan sayfada giriş yap.

## Kontrol

```powershell
node --version
git --version
```

İkisi de sürüm numarası yazıyorsa hazırsın.

## Yalnız gerekince

| İş | Komut |
|---|---|
| Python araçları | `winget install astral-sh.uv` |
| Video ve ses | `winget install Gyan.FFmpeg` |
| 3D | `winget install BlenderFoundation.Blender` |
| GitHub'da paylaşma | `winget install GitHub.cli` |
| Hugging Face'te paylaşma | `uv tool install huggingface_hub` |

## Sık hatalar

| Belirti | Çözüm |
|---|---|
| Komut bulunamadı | PowerShell'i kapatıp yeniden aç |
| "Betik çalıştırma devre dışı" | `claude` yerine `claude.cmd`, `npm` yerine `npm.cmd` yaz |
| Giriş sayfası açılmıyor | Terminalde görünen adresi tarayıcıya yapıştır |
| Başka bir hata | Hata metnini ajana yapıştır; içinde şifre veya anahtar olmasın |
