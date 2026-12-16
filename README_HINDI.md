# SATLAPUR AI STUDIO 2K26 — Working Starter v1.1

## इस APK में सच में काम करता है
- फोन से फोटो चुनना
- ब्लैक एंड व्हाइट फिल्टर
- वार्म कलर फिल्टर
- ब्राइटनेस बढ़ाना/घटाना
- ओरिजिनल फोटो वापस लाना
- हिंदी Voice Recognition से इन कमांड को चलाना: ब्लैक एंड व्हाइट, वार्म, ब्राइट, सेव, ओरिजिनल
- चुनी हुई फोटो पर टेक्स्ट लगाकर साधारण पोस्टर बनाना
- JPEG को Gallery के Pictures/SatlapurAIStudio फोल्डर में सेव करना

## अभी शामिल नहीं है
वीडियो कटिंग/ट्रांजिशन/म्यूजिक मिक्सिंग और क्लाउड AI जनरेशन अभी इस बिल्ड में नहीं हैं। इन्हें अलग चरण में जोड़ना होगा। Voice recognition फोन की उपलब्ध speech service पर निर्भर है और कुछ फोन में इंटरनेट लग सकता है।

## मोबाइल से APK
1. ZIP डाउनलोड करके Extract करें।
2. GitHub पर नया repository बनाएं।
3. Extract की गई सभी फाइलें repository में upload करें।
4. Actions टैब में Android APK Build workflow चलाएं।
5. सफल build के बाद Artifacts से `Satlapur-AI-Studio-debug-apk` ZIP डाउनलोड करें।
6. ZIP के अंदर `app-debug.apk` इंस्टॉल करें।

## Build note
GitHub Actions workflow में Gradle 8.9 और JDK 17 का उपयोग है। APK debug-signed होगा, परीक्षण के लिए इंस्टॉल किया जा सकता है।
