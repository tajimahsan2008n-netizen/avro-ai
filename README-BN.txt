AVRO AI — OpenAI API সহ Netlify Deploy
=====================================

এই প্যাকেজে রয়েছে:
- index.html: আপনার দেওয়া AVRO AI ইন্টারফেস, OpenAI সংযোগের জন্য পরিবর্তিত
- netlify/functions/chat.js: API Key সুরক্ষিত রাখার সার্ভার ফাংশন
- netlify.toml: Netlify build configuration

Netlify-তে সেটআপ:
1. ZIP ফাইলটি Extract করুন।
2. Netlify-তে আপনার বিদ্যমান সাইট খুলুন।
3. Netlify Functions চালাতে Git repository-তে এই ফাইলগুলো যুক্ত করে push করুন এবং Netlify-তে সেই repository connect করুন। বিকল্পভাবে কম্পিউটারে Netlify CLI ব্যবহার করে এই ফোল্ডার থেকে deploy করুন। শুধু HTML ফাইল upload করলে server function deploy হবে না।
4. Site configuration (বা Site settings) > Environment variables-এ যান।
5. নতুন variable যোগ করুন:
   Key: OPENAI_API_KEY
   Value: আপনার OpenAI API Key
6. চাইলে আরেকটি variable যোগ করতে পারেন:
   Key: OPENAI_MODEL
   Value: gpt-4.1-mini
7. Environment variable যোগ/পরিবর্তনের পর নতুন deploy দিন।
8. লাইভ সাইটে গিয়ে একটি সাধারণ প্রশ্ন করে পরীক্ষা করুন।

গুরুত্বপূর্ণ:
- API Key কখনো index.html, JavaScript, GitHub public repository বা chat-এ রাখবেন না।
- API ব্যবহার করতে OpenAI API billing/credits সক্রিয় থাকতে হবে। ChatGPT subscription API usage অন্তর্ভুক্ত করে না।
- Netlify Function URL: /.netlify/functions/chat
- এই সংস্করণে কথোপকথনের সাম্প্রতিক ১০টি turn browser থেকে function-এ পাঠানো হয়; OpenAI request-এ store=false ব্যবহৃত হয়েছে।
- পাবলিক ব্যবহারের আগে Netlify-তে rate limiting/abuse protection এবং প্রয়োজন হলে user authentication যোগ করার পরামর্শ দেওয়া হচ্ছে, কারণ উন্মুক্ত endpoint অন্যরাও ব্যবহার করতে পারে।
- OpenAI সংযোগ ব্যর্থ হলে বাংলা Wikipedia fallback চেষ্টা করা হয়।

ফাইলের গঠন:
index.html
netlify.toml
netlify/functions/chat.js
