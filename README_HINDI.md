# SATLAPUR AI STUDIO 2K26

यह Android starter project है। इसमें हिंदी voice-to-text, फोटो/वीडियो picker और editing mode UI है।

## अभी क्या काम करता है
- हिंदी में बोलकर निर्देश लिखना (फोन की speech recognition सेवा के जरिए)
- फोटो/वीडियो चुनना
- Reel, Photo, Poster, Banner, Story और Video mode चुनना
- एडिटिंग रिक्वेस्ट का preview

## अभी क्या जोड़ना बाकी है
यह पहला starter APK असली AI वीडियो/फोटो render नहीं करता। उसके लिए सुरक्षित backend/API चाहिए। API key को APK में सीधे न रखें। अगली iteration में backend endpoint, upload, render job और download flow जोड़ें।

## मोबाइल से APK बनाने का तरीका
1. मोबाइल ब्राउज़र में GitHub खोलें और नया repository बनाएं।
2. इस ZIP की सभी फाइलें repository में upload करें (ZIP को पहले extract करें)।
3. GitHub repository में Actions टैब खोलें।
4. नीचे दिया गया workflow `.github/workflows/android.yml` में रखें।
5. Actions में Android APK Build चलाएं।
6. Build पूरा होने पर Artifacts में `Satlapur-AI-Studio-debug-apk` डाउनलोड करें।
7. ZIP खोलकर `app-debug.apk` इंस्टॉल करें। फोन में “Install unknown apps” की अनुमति देनी पड़ सकती है।

## सुरक्षा
- इस starter में कोई API key शामिल नहीं है।
- AI सेवा जोड़ते समय API key server पर रखें, Android app में नहीं।
