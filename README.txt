মাহনুর ডিজিটাল সার্ভে ও ভূমি সেবা — Firebase Desk Starter

ফাইল:
- index.html: লগইন, গ্রাহক নিবন্ধন, আবেদন ব্যবস্থাপনা
- firestore.rules: Firebase ডেটাবেস নিরাপত্তা নিয়ম

সহজ সেটআপ:
1) Firebase Console > Build > Authentication > Get started > Email/Password Enable করুন।
2) Firebase Console > Build > Firestore Database > Create database করুন (Production mode)।
3) Firestore > Rules-এ firestore.rules ফাইলের সম্পূর্ণ লেখা বসিয়ে Publish করুন।
4) Authentication > Users > Add user দিয়ে ১টি পরিচালক এবং ৫টি কর্মচারীর ইমেইল/পাসওয়ার্ড তৈরি করুন।
5) প্রতিটি অ্যাকাউন্টের UID কপি করুন।
6) Firestore > Data > Start collection: users
   Document ID হিসেবে পরিচালকের UID দিন; field:
   name (string) = সার্ভেয়ার সোহেল শিকদার
   role (string) = admin
7) একই users collection-এ প্রতিটি কর্মচারীর UID দিয়ে document তৈরি করুন:
   name (string) = কর্মচারীর নাম
   role (string) = employee
8) index.html GitHub repository-র root-এ আপলোড করে index.html নামে রাখুন।

গুরুত্বপূর্ণ:
- users collection-এ role সেট না করলে লগইন হবে না।
- নতুন কর্মচারীর অ্যাকাউন্ট কেবল অ্যাডমিন/বিশ্বস্ত ব্যক্তি Firebase Console থেকে তৈরি করবেন।
- এই প্রাথমিক সংস্করণে ডকুমেন্ট আপলোড, SMS, পেমেন্ট, সরকারি পোর্টালে স্বয়ংক্রিয় জমা, কর্মচারীভিত্তিক সীমিত রেকর্ড দেখা, এবং পূর্ণাঙ্গ audit log নেই।
- সরকারি পোর্টালে আবেদন জমা দিতে সংশ্লিষ্ট সরকারি সাইটে অনুমোদিতভাবে প্রবেশ করে হাতে কাজ সম্পন্ন করতে হবে; tracking number এখানে সংরক্ষণ করা যায়।
- গ্রাহকের পূর্ণ NID, OTP, PIN বা পাসওয়ার্ড এই সিস্টেমে লিখবেন না।
- Firestore Rules-এ কর্মচারীরা গ্রাহক/আবেদন দেখতে ও নতুন তথ্য যোগ করতে পারে; পরিবর্তন/মুছে ফেলার অধিকার অ্যাডমিনের।
- API key ওয়েব অ্যাপের config-এ থাকতে পারে, তবে Google Cloud API restrictions, Firebase Authentication ও Rules সঠিকভাবে রাখুন।
