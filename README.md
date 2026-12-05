# Automatic Thank-You Message on Server Boost

> An event that watches member updates, and when someone boosts the server it sends a tidy thank-you message in the system messages channel or a channel you choose, with the current boost count.

[🌐 Live page / صفحة المشروع](https://ahmadds.qzz.io/w/boost-thanks)

**Language:** JavaScript  
`Discord` `discord.js` `Events` `Boost` `Embed` `guildMemberUpdate` `Bot` `Code`

## 🚀 Setup
1. Put the code in a `guildMemberUpdate.js` file inside the `events` folder
2. Make sure the bot runs the members intent `GatewayIntentBits.GuildMembers` and also enable it in the Developer Portal (Server Members Intent)
3. (Optional) put a channel ID in `CHANNEL_ID`, otherwise the message goes to the system messages channel
4. Start the bot with the {{Run command}}, and when someone boosts the server the message appears

```bash
# Run command
node index.js
```

## 🚀 طريقة التشغيل
1. ضع الكود في ملف `guildMemberUpdate.js` داخل مجلد `events`
2. تأكد أن البوت يشغّل Intent الأعضاء `GatewayIntentBits.GuildMembers` وفعّله أيضاً في Developer Portal (Server Members Intent)
3. (اختياري) ضع آيدي روم في `CHANNEL_ID` وإلا تُرسل الرسالة لروم رسائل النظام
4. شغّل البوت عن طريق {{أمر التشغيل}}، ولما أحد يبوست السيرفر تظهر الرسالة

## 💻 Code

See [`guildMemberUpdate.js`](guildMemberUpdate.js).

## 📝 بالعربي

**كود رسالة شكر تلقائية عند بوست السيرفر**

حدث يراقب تحديث الأعضاء، ولما أحد يعمل بوست للسيرفر يرسل رسالة شكر منسّقة في روم رسائل النظام أو روم تحدده، مع عدد البوستات الحالي.

---
Made with ❤️ — more projects at https://ahmadds.qzz.io

📦 [All versions / كل الإصدارات](https://github.com/lnmx7/boost-thanks/releases)
