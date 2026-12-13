# BotPanel (Android APK)

Phone par hi multiple Telegram bots host karne wala app. Koi email/password/backend nahi.
Har bot ke liye long-polling chalti hai, isliye message aate hi reply jaata hai.

## APK banane ke steps
1. GitHub par naya repo banao, is folder ki saari files push karo (`.github` folder samet).
   Terminal: `git init && git add . && git commit -m init && git branch -M main && git remote add origin <repo-url> && git push -u origin main`
2. Repo > **Actions** tab > "Build APK" run hone do (ya **Run workflow** dabao). ~3-5 minute.
3. Run kholo > neeche **Artifacts** > `BotPanel-apk` download > zip kholo > `app-debug.apk` phone mein install karo.

## Use
- @BotFather se token lo, app mein paste karo, **Add & start**. Jitne chahein bots add karo.
- Har bot: Overview/Users/Commands/Broadcast/Settings. Switch se start/stop.
- Pehli baar **Background fix** dabake battery optimization band karo, warna phone bots ko sula sakta hai.
- Notification (bots running) hatao mat, wahi service ko zinda rakhti hai.

## Limits
- Bots tabhi chalte hain jab phone on aur internet par ho.
- Sirf text replies; token phone ki private app storage mein plain text rehta hai.
