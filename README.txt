মাহমুদ টেলিকম - হিসাবের ওয়েবসাইট (লাইভ সিঙ্ক সহ)

ফাইল: index.html, config.js, logo.png (নিজের লোগো এই নামে রাখুন)

=== মোবাইল + কম্পিউটারে একই হিসাব (ফ্রি, Firebase) ===
1) console.firebase.google.com → Add project (যেকোনো নাম, Analytics বন্ধ রাখুন)
2) Build → Authentication → Get started → Email/Password চালু করুন → Users → Add user
   (একটা ইমেইল ও পাসওয়ার্ড দিন, যেমন mahmud@shop.com — এটাই সাইটের লগইন)
3) Build → Firestore Database → Create database → Production mode → Rules ট্যাবে নিচেরটা বসিয়ে Publish:

rules_version = '2';
service cloud.firestore {
  match /databases/{d}/documents {
    match /shop/{doc} { allow read, write: if request.auth != null; }
  }
}

4) Project settings (⚙) → Your apps → Web (</>) → Register → দেখানো firebaseConfig থেকে
   apiKey, authDomain, projectId, appId config.js ফাইলে বসান।
5) Authentication → Settings → Authorized domains → Add domain: আপনার-নাম.github.io
6) GitHub: নতুন repository → সব ফাইল Upload → Settings → Pages → Branch: main → Save।
   লিংক খুলে ইমেইল/পাসওয়ার্ড দিয়ে ঢুকুন। মোবাইল ও কম্পিউটার দুই জায়গাতেই একই লিংক ও লগইন।

পুরনো ব্যাকআপ (.json): সেটিং ট্যাব → "ব্যাকআপ ফাইল ইমপোর্ট"।
