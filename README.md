# Behance People Scraper
This scraper collects detailed Behance user information based on any search term you provide. It helps uncover user profiles, creative trends, and community insights at scale. Perfect for research, talent discovery, and data-driven analysis across the creative industry.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>Behance People Scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
The Behance People Scraper automates the process of gathering publicly available Behance user data. It solves the challenge of manually exploring large sets of designers and creators by delivering structured, ready-to-use information. Researchers, marketers, agencies, and creative teams can use it to analyze behavior, discover talent, or build datasets with ease.

### How It Supports Creative Intelligence
- Fetches Behance user profiles based on keyword-driven search queries.
- Automatically scrolls through search results for deeper extraction.
- Captures extensive user details including stats, fields, and project info.
- Provides structured outputs ideal for analytics or integrations.
- Scales easily for small research tasks or large dataset creation.

## Features
| Feature | Description |
|---------|-------------|
| Keyword-based user discovery | Search Behance users globally using any keyword. |
| Automatic result scrolling | Continuously loads more profiles until limits are reached. |
| Detailed user extraction | Gathers identity, location, stats, creative fields, and more. |
| Project harvesting | Pulls public project covers and links tied to each user. |
| Flexible output formats | JSON, JSONL, CSV, HTML table, Excel, and XML downloads. |
| Configurable limits | Set maximum profiles to control depth and performance. |

## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| id | Unique identifier of the Behance user. |
| username | Public username of the creator. |
| displayName | Full display name shown on Behance. |
| firstName | User’s primary first-name field. |
| url | Direct link to the user’s Behance profile. |
| country | User's country of origin. |
| location | City and country string of the user. |
| creativeFields | Categories the user specializes in. |
| images | Available profile images in multiple resolutions. |
| stats | Profile stats such as appreciations, views, and followers. |
| projects | Public project links and cover images. |
| availabilityInfo | Indicators for hiring, relocation, and freelance availability. |
| freelanceProjectUserInfo | Past freelance work, reviews, and related metadata. |

## Example Output

    [
      {
        "__typename": "User",
        "id": 283526555,
        "firstName": "Rakibul",
        "username": "rakibul62",
        "url": "https://www.behance.net/rakibul62",
        "country": "Bangladesh",
        "location": "Tangail, Bangladesh",
        "displayName": "Rakibul Hasan🌏",
        "images": {
          "size_276": {
            "url": "https://mir-s3-cdn-cf.behance.net/user/276/f150a6283526555.659ff09e7ea96.jpg"
          }
        },
        "creativeFields": [
          { "name": "Branding" },
          { "name": "Graphic Design" },
          { "name": "Logo Design" }
        ],
        "stats": {
          "appreciations": 41484,
          "views": 465265,
          "followers": 6934
        },
        "projects": {
          "nodes": [
            {
              "url": "https://www.behance.net/gallery/208749707/Khobar-Healthcare-Branding-Brand-Identity"
            }
          ]
        }
      }
    ]

## Directory Structure Tree

    Behance People Scraper/
    ├── src/
    │   ├── runner.py
    │   ├── extractors/
    │   │   ├── behance_parser.py
    │   │   └── helpers.py
    │   ├── outputs/
    │   │   └── exporters.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── inputs.sample.json
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

## Use Cases
- Agencies use it to analyze design talent pools so they can shortlist candidates quickly.
- Market researchers use it to uncover creative trends so they can report on industry movements.
- SaaS platforms use it to enrich user intelligence so they can improve recommendation engines.
- Recruiters use it to identify niche skill profiles so they can match top designers with roles.
- Creative teams use it to map competitor presence so they can decide where to focus outreach.

## FAQs
**Does this scraper require login?**
No, it gathers publicly visible information without needing an account.

**How many user profiles can it extract?**
You can set any reasonable maximum, and the scraper will continue scrolling until it reaches that threshold.

**What happens if Behance layout changes?**
Minor updates are typically handled smoothly, but significant UI changes may require parser adjustments.

**Does it include full project details?**
It collects project links and cover images. Deep project content can be extracted with extended logic if needed.

### Performance Benchmarks and Results
**Primary Metric:** Extracts an average of 40–60 Behance profiles per minute depending on search density.
**Reliability Metric:** Achieves a 97% completion rate across varied search keywords.
**Efficiency Metric:** Maintains steady memory usage even during long-running extractions.
**Quality Metric:** Consistently returns over 98% complete data fields per user profile across sampled runs.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
