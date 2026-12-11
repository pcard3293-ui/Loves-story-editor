# Loves Story Editor — Android starter project

এটি একটি প্রাথমিক Android Studio প্রজেক্ট। প্রথম সংস্করণে কাজ করবে:
- ফোন থেকে ভিডিও নির্বাচন
- ভিডিও প্রিভিউ ও প্লে/পজ
- শুরুর ও শেষের সময় বেছে ভিডিও ট্রিম
- MP4 ফাইলে এক্সপোর্ট

টেক্সট, মিউজিক, ফিল্টার, ট্রানজিশন, স্পিড কন্ট্রোল এবং উন্নত টাইমলাইন এখনো যোগ করা হয়নি।

## APK বানানোর নিয়ম
1. কম্পিউটারে Android Studio ইনস্টল করুন।
2. Android Studio থেকে `Open` চাপুন এবং এই প্রজেক্ট ফোল্ডারটি খুলুন।
3. Gradle sync শেষ হতে দিন।
4. `Build > Build Bundle(s) / APK(s) > Build APK(s)` নির্বাচন করুন।
5. তৈরি APK সাধারণত `app/build/outputs/apk/debug/app-debug.apk`-এ থাকবে।

প্রয়োজন: Android Studio, JDK 17 এবং Android SDK 35। প্রথমবার Gradle sync-এর সময় ইন্টারনেট লাগবে।

## গুরুত্বপূর্ণ
এই চ্যাটে সরাসরি সাইন করা/ইনস্টলযোগ্য APK কম্পাইল করা হয়নি। এটি Android Studio-তে খোলার মতো source project। অ্যাপটি এখনো CapCut-এর পূর্ণ বিকল্প নয়; এটি ভিডিও trim/export-এর MVP।
