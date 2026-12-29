# ইমেজে তারিখ ও সময় স্ট্যাম্প — Android APK প্রজেক্ট

আপনার `image-datetime-stamp-3.html` ফাইলটিকে Android WebView অ্যাপে র‍্যাপ করা হয়েছে এবং GitHub Actions ওয়ার্কফ্লো যুক্ত করা হয়েছে যাতে GitHub-এ পুশ করলেই স্বয়ংক্রিয়ভাবে APK তৈরি হয়।

## যেসব ফিচার Android-এর জন্য যুক্ত করা হয়েছে
- **ছবি সিলেক্ট করা:** `<input type="file">` এর জন্য Android File Chooser (`onShowFileChooser`) সেটআপ করা আছে।
- **ডাউনলোড / সেভ করা:** `ডাউনলোড` বাটনে চাপ দিলে ছবিটি সরাসরি ফোনের গ্যালারির `Pictures/ImageStamp/` ফোল্ডারে সেভ হবে (Android 10+ এ কোনো এক্সট্রা পারমিশন ছাড়াই)।
- **মূল HTML অপরিবর্তিত:** অটো SIEMENS লোগো ডিটেকশন, রং নির্বাচন, ম্যানুয়াল বক্স ড্র্যাগ এবং বাংলা UI সম্পূর্ণ আগের মতোই আছে।

## GitHub থেকে APK তৈরি ও ডাউনলোড করার ধাপ
1. এই ZIP ফাইলটি আনজিপ (extract) করুন।
2. GitHub-এ একটি নতুন রিপোজিটরি (public বা private) তৈরি করুন।
3. আনজিপ করা **সব ফাইল ও ফোল্ডার** (`.github/workflows/build-apk.yml` সহ) রিপোজিটরিতে পুশ/আপলোড করুন।
   - টার্মিনাল দিয়ে করতে চাইলে ফোল্ডারের ভেতরে গিয়ে:
     ```bash
     git init
     git add .
     git commit -m "Initial Android APK setup"
     git branch -M main
     git remote add origin https://github.com/<আপনার-ইউজারনেম>/<রিপোর-নাম>.git
     git push -u origin main
     ```
4. GitHub রিপোজিটরির **Actions** ট্যাবে যান। সেখানে **Build Android APK** ওয়ার্কফ্লোটি চলতে দেখবেন (প্রায় ১–২ মিনিট সময় নেবে)।
5. বিল্ড সফল হলে (সবুজ টিক চিহ্ন) রানটির ভেতরে ঢুকে **Artifacts** সেকশন থেকে `image-datetime-stamp-apk` ডাউনলোড করুন।
6. ডাউনলোড হওয়া ZIP আনজিপ করলে `app-debug.apk` পাবেন—সেটি Android ফোনে ইনস্টল করে ব্যবহার করুন।

> **নোট:** ভবিষ্যতে HTML পরিবর্তন করতে চাইলে শুধু `app/src/main/assets/index.html` আপডেট করে `main` ব্রাঞ্চে পুশ করলেই নতুন APK তৈরি হয়ে যাবে। চাইলে Actions ট্যাব থেকে ম্যানুয়ালিও **Run workflow** চাপতে পারবেন।
