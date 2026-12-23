<a href="https://play.google.com/store/apps/details?id=app.kamsoura"><img src="images/cover.png" width="100%" alt="KamSoura app"></a>

<p align="center">
<a href="https://play.google.com/store/apps/details?id=app.kamsoura"><img alt="Get it on Google Play" src="https://img.shields.io/badge/Get_it_on_Google_Play-123f33?style=for-the-badge&logo=googleplay&logoColor=white"></a>
<a href="https://ezzdeenshamaly.github.io/#work"><img alt="All my apps" src="https://img.shields.io/badge/All_my_apps-0f766e?style=for-the-badge"></a>
<a href="https://wa.me/970597074703"><img alt="Contact me" src="https://img.shields.io/badge/Contact_me-132320?style=for-the-badge"></a>
</p>

KamSoura (كم سعرة؟) counts the calories of Arabic food. Take a photo of your plate, pick the dish the app suggests, and set the amount. You can also type a meal in everyday Arabic, and the app works out each dish.

## Screens

<table>
<tr>
<td align="center" width="20%"><img src="images/screen-1.png" alt="KamSoura: Photo"><br><sub>Photo</sub></td>
<td align="center" width="20%"><img src="images/screen-2.png" alt="KamSoura: Today"><br><sub>Today</sub></td>
<td align="center" width="20%"><img src="images/screen-3.png" alt="KamSoura: Typed meal"><br><sub>Typed meal</sub></td>
<td align="center" width="20%"><img src="images/screen-4.png" alt="KamSoura: Ramadan"><br><sub>Ramadan</sub></td>
<td align="center" width="20%"><img src="images/screen-5.png" alt="KamSoura: Search"><br><sub>Search</sub></td>
</tr>
</table>

## What it does

- **Photo to calories:** Claude vision suggests three dishes, and the user confirms the right one
- **Typed meals:** "half a plate of kabsa, two loaves and a cup of laban" becomes three logged items
- **100 Arabic dishes** from the Gulf, the Levant, Egypt and the Maghreb. The numbers come from the app's own list, not from the AI
- **Ramadan mode:** splits the day between iftar and suhoor by the city's prayer times
- **Private by design:** anonymous account, plate photos are not stored, no ads

## How it is built

| Part | Details |
|---|---|
| **App** | Flutter, BLoC, go_router, Freezed, Clean Architecture |
| **Backend** | Supabase with Edge Functions, so no AI key is inside the app |
| **AI** | Claude vision, chosen after comparing Claude, Gemini and OpenAI on real plates |
| **Payments** | In-app subscriptions with RevenueCat |
| **Quality** | 550+ automated tests, GitHub Actions, Sentry |

**My role:** My own product. I did the idea, design, code, backend and Google Play release.

This page presents the app. The source code is private, and I am happy to walk you through it on a call.

<div dir="rtl">

## بالعربي

كم سعرة؟ بيحسب سعرات الأكل العربي: صوّر صحنك أو اكتب أكلك بلهجتك. فيه وضع خاص لرمضان، وبدون إعلانات.

</div>

---

Built by [Ezzdeen Shamaly](https://github.com/EzzdeenShamaly), Flutter developer. [Portfolio](https://ezzdeenshamaly.github.io) · [LinkedIn](https://www.linkedin.com/in/ezzdeen-shamaly) · [Email](mailto:ezzdeenshamali@gmail.com)
