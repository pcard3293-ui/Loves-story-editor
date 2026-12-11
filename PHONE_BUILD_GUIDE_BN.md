# ফোন থেকে APK বানানো

এই ZIP-এ মূল Android Studio প্রজেক্টের সঙ্গে GitHub Actions cloud-build workflow যোগ করা হয়েছে।

1. ZIP Extract করুন।
2. GitHub-এ একটি নতুন repository তৈরি করুন।
3. Extract করা `LovesStoryEditor` ফোল্ডারের ভেতরের সব ফাইল repository-তে upload করুন (root-এ `app`, `build.gradle.kts`, `settings.gradle.kts`, `.github` থাকবে)।
4. GitHub repository-তে Actions tab খুলুন। প্রথমবার Actions enable করতে হতে পারে।
5. `Build Android APK` workflow নির্বাচন করে `Run workflow` চাপুন।
6. Build সফল হলে workflow run-এর নিচে `Artifacts` থেকে `Loves-Story-Editor-debug-apk` ডাউনলোড করুন।
7. ZIP artifact খুলে `app-debug.apk` ফোনে ইনস্টল করুন।

নোট: এটি debug APK; Play Store-এ প্রকাশের জন্য signed release build নয়। Build fail হলে Actions-এর log দেখে ত্রুটি ঠিক করতে হবে। APK ইনস্টল করার আগে কেবল নিজের/বিশ্বস্ত source-এর build ব্যবহার করুন।
