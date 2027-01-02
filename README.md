<p align="center"><img src="images/icon.png" width="110" alt="Closetra app icon"></p>

<h1 align="center">Closetra</h1>

<p align="center">Turn the clothes you already own into outfits.</p>

<p align="center"><a href="https://apps.apple.com/app/id6850379332"><b>Download on the App Store</b></a></p>

<p align="center">Free · iPhone · English & Türkçe</p>

<p align="center">
  <img src="images/today.jpg" width="30%" alt="Daily outfit suggestion based on the weather">
  <img src="images/wardrobe.jpg" width="30%" alt="Digital wardrobe">
  <img src="images/outfits.jpg" width="30%" alt="Saved outfits">
</p>

<p align="center">
  <a href="https://www.tiktok.com/@closetra.app"><img src="media/tour.gif" width="280" alt="A quick tour: clothes fly into the phone, get combined into an outfit, and the app suggests what to wear for the weather"></a>
  &nbsp;
  <a href="https://www.tiktok.com/@closetra.app"><img src="media/coffee.gif" width="280" alt="Animated story: invited for coffee in ten minutes, she opens Closetra, wears the outfit it picks and meets her friend"></a>
</p>

<p align="center"><sub>Left: a quick tour. Right: coffee in ten minutes, and Closetra picks the outfit. Captions are in Turkish.<br>Watch with sound <a href="https://www.tiktok.com/@closetra.app">on TikTok</a>. The story was animated with AI, the app screens are real.</sub></p>

## The idea

A full closet and still nothing to wear. Closetra keeps every piece you own in one place, then suggests what to put on today: from your own clothes, for today's weather.

## See it in action

<table>
<tr>
<td width="280"><img src="media/today.gif" width="260" alt="Scrolling through today's outfit and asking for another one"></td>
<td valign="top">

### What to wear today

The app reads the weather, you pick the occasion, and it puts an outfit together. It also tells you why the pieces work.

- **Another one** gives you a new look
- **Thumbs down** asks what was wrong, and that pairing doesn't come back
- Layers, fit, thickness and colors all have rules: no slim coat over a bulky hoodie

</td>
</tr>
<tr>
<td valign="top">

### Outfits you can come back to

Save a suggestion or build your own look, give it a name and mark your favorites.

- Log what you wore with one tap
- Plan the whole week by the forecast
- Get a packing list for your next trip

</td>
<td width="280"><img src="media/outfits.gif" width="260" alt="Opening a saved outfit called Paris"></td>
</tr>
<tr>
<td width="280"><img src="media/insights.gif" width="260" alt="Wardrobe insights: style, color palette and most worn pieces"></td>
<td valign="top">

### What your closet says about you

Closetra compares your clothes with 21 styles and names your color palette.

- Your style, with the pieces that create the vibe
- Colors that match, and colors worth adding
- Most worn pieces and cost per wear

</td>
</tr>
</table>

## How it's built

| Part | Technology |
|---|---|
| App | React Native, Expo, TypeScript |
| Photo recognition | Marqo FashionSigLIP, running on the phone with ONNX Runtime |
| Outfit suggestions | Rules written for this app, running on the phone |
| Account and sync | Supabase, with row level security so each account can only reach its own data |
| Weather | [Open-Meteo](https://open-meteo.com/) (CC BY 4.0) |

The source code is private. This page only introduces the app.

## Privacy and contact

No ads, no tracking. [Privacy policy](https://claude.ai/artifact/83erbhTdEQehxc6zvWRzsQ#privacy) · closetra.app@gmail.com · [TikTok](https://www.tiktok.com/@closetra.app)

<details>
<summary><b>Türkçe</b></summary>
<br>

Closetra, dolabındaki kıyafetlerden havaya ve gününe uygun kombinler önerir. Kıyafetlerini fotoğraflayıp dijital gardrobunu oluşturur, kombinlerini kaydeder, haftanı ve bavulunu planlarsın. Gardrop analizi tarzını, renk paletini ve en çok giydiklerini gösterir. Uygulama ücretsiz ve Türkçe.

</details>
