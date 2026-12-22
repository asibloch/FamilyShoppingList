# רשימת קניות משפחתית

אפליקציית רשימת קניות משותפת למשפחה — כולם פותחים את אותו קישור מהטלפון,
מוסיפים פריטים, מסמנים מה נקנה, והכול מתעדכן לכולם בזמן אמת (Firebase Realtime Database).

## הפעלה (פעם אחת)

1. צרו פרויקט ב־[Firebase Console](https://console.firebase.google.com) (אפשר לדלג על Analytics).
2. Build ← Realtime Database ← Create Database ← Start in locked mode.
3. בלשונית Rules הדביקו את הכללים הבאים ולחצו Publish
   (מחליפים את `yk83VkmaAbvp` בקוד הרשימה שב־`config.js` אם שיניתם אותו):

```json
{
  "rules": {
    "lists": {
      "yk83VkmaAbvp": {
        ".read": true,
        ".write": true
      }
    }
  }
}
```

4. Project settings ← Your apps ← Web (`</>`) ← Register, והעתיקו את `firebaseConfig` ל־`config.js`.
5. הקישור למשפחה: `https://asibloch.github.io/FamilyShoppingList/?r=yk83VkmaAbvp`
   אפשר להוסיף למסך הבית מהדפדפן (שיתוף ← הוסף למסך הבית).
