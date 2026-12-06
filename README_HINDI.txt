NEW EKTA COVER MANAGER — Android APK project

यह ZIP Android Studio में खोलने योग्य Android प्रोजेक्ट है। इसमें आपका मौजूदा कवर-इन्वेंटरी वेब ऐप Android WebView में पैक किया गया है।

अभी शामिल:
- Android ऐप का नाम और लॉन्चर आइकन
- मोबाइल में ऐप की तरह खुलना
- कवर फोटो चुनने के लिए फोन की फाइल/गैलरी पिकर
- मौजूदा डिजाइन, मॉडल, अलग स्टॉक और डिजाइन-स्तर के खरीद/बिक्री रेट
- IndexedDB आधारित लोकल सेविंग (WebView के अंदर)

महत्वपूर्ण सीमाएँ:
- यह प्रोजेक्ट APK फाइल नहीं है; APK बनाने के लिए Android Studio और Android SDK वाला कंप्यूटर चाहिए।
- ऑनलाइन ऑटो-बैकअप अभी जुड़ा नहीं है। ऐप में फिलहाल मैन्युअल JSON बैकअप/रिस्टोर है। इंटरनेट permission भविष्य के क्लाउड सिंक के लिए रखी गई है, लेकिन कोई Firebase/Supabase अकाउंट या सर्वर कॉन्फ़िगर नहीं है।
- APK इंस्टॉल करने से पहले फोन में कुछ टेस्ट डेटा डालकर ऐप बंद/खोलकर देखें और JSON बैकअप डाउनलोड करके सुरक्षित रखें।

APK बनाने का तरीका:
1. Windows कंप्यूटर पर Android Studio इंस्टॉल करें: https://developer.android.com/studio
2. Android Studio खोलें → Open → इस ZIP को Extract करने के बाद NEW_EKTA_ANDROID फोल्डर चुनें।
3. Gradle Sync पूरा होने दें। जरूरत पड़े तो Android SDK Platform 35 इंस्टॉल करें।
4. Build → Build Bundle(s) / APK(s) → Build APK(s) चुनें।
5. APK आमतौर पर app/build/outputs/apk/debug/app-debug.apk में बनेगा।
6. उस APK को अपने Android फोन में भेजकर खोलें और Install करें। Android फोन पूछे तो इस स्रोत से इंस्टॉल की اجازت दें।

अगर आप सिर्फ फोन इस्तेमाल करते हैं और आपके पास कंप्यूटर नहीं है, तो बताइए; APK बनाने का दूसरा रास्ता समझाऊँगा।
