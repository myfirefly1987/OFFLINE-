# होम स्क्रीन पर ऐप की तरह लगाने के लिए (PWA)

Chrome `content://` या `file://` पते पर "Add to Home screen" नहीं देता। इसलिए यह फ़ोल्डर
किसी https पते पर रखना पड़ता है — फिर Chrome असली आइकन के साथ ऐप इंस्टॉल करता है और
पहली बार खुलने के बाद पूरा ग्रंथालय बिना इंटरनेट भी चलता है।

## GitHub Pages पर मुफ़्त होस्ट करें (5 कदम)

1. github.com पर खाता बनाएँ।
2. **New repository** → नाम `sanatan` → Public → Create.
3. **Add file → Upload files** → इस फ़ोल्डर की चारों फ़ाइलें अपलोड करें
   (`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`) → Commit.
4. **Settings → Pages** → Branch: `main`, folder `/ (root)` → Save.
   एक-दो मिनट में पता मिलेगा: `https://<आपका-नाम>.github.io/sanatan/`
5. फ़ोन के Chrome में वह पता खोलें → ⋮ मेन्यू → **Add to Home screen** / **Install app**।

अब होम स्क्रीन पर ॐ वाला आइकन होगा, और ऐप इंटरनेट के बिना भी खुलेगा।
