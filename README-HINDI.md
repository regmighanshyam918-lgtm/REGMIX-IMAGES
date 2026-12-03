# REGMIX IMAGES — Android APK starter

Yeh project is tarah banaya hai ki public users wallpapers dekh/download kar saken, lekin upload sirf owner kar sake. Upload ki security Firebase Auth UID se Firestore aur Storage rules mein enforce hoti hai. Sirf app mein button chhupana security nahi hoti.

## 1) Firebase free setup
1. https://console.firebase.google.com par project banao.
2. Project mein **Authentication > Sign-in method > Email/Password** enable karo.
3. Authentication > Users mein apna owner email/password add karo.
4. Us user ka **UID** copy karo.
5. Firestore Database create karo (production mode).
6. Storage enable karo. Firebase plan/region ke hisaab se Storage billing eligibility ya billing account maang sakta hai; free rehne ki guarantee nahi.
7. Project settings > Your apps > Web app add karo. Firebase config copy karke `firebase-config.js` mein placeholders replace karo. `OWNER_EMAIL` mein apna email likho.
8. `firestore.rules` aur `storage.rules` mein dono jagah `PASTE_OWNER_UID_HERE` ko apne UID se replace karo. Firebase Console ke Rules tab mein respective rules publish karo.

## 2) APK build (mobile se GitHub)
1. Is ZIP ko extract karke GitHub par naya repository banao.
2. Saari files/folders upload karo; `.github/workflows/build-apk.yml` bhi upload hona chahiye.
3. GitHub repository > Actions > **Build REGMIX APK** > Run workflow.
4. Build complete hone par workflow ke Artifacts mein `REGMIX-IMAGES-APK` download karo. ZIP ke andar `app-debug.apk` milega.

## 3) Important
- Firebase config public web config hota hai; owner UID rules mein hi private write access enforce hoti hai. Password kabhi code mein mat likhna.
- `OWNER_EMAIL` ko apne email se badlo; app dashboard isi email par dikhata hai.
- Firebase Storage ke current free-plan limits/eligibility check karo. Agar Storage enable karne par billing maange, pehle ruk kar confirm karo.
- APK tab tak images load/upload nahi karega jab tak Firebase setup aur rules publish nahi hote.
- Public read ka matlab uploaded wallpapers sab dekh sakte hain. Upload sirf tumhare authenticated UID se hoga.
