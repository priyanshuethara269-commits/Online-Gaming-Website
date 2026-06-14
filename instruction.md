# WD_001: Online Gaming Website

## 1. Project Overview / Context

PixelRush Arena needs a responsive online gaming website for a fictional browser based game portal. The website will present game cards, a searchable game library, a leaderboard, community news, and a simple contact section.

The goal is to create a front end website prototype that can run locally in a browser and can be reviewed without a paid service. The site is for free arcade style games only. The site must not include gambling, betting, real money play, payment flow, account registration, backend service, or database connection.

The package covers one website source code folder, one README file, and two preview screenshots.

## 2. Client Reference

| Field | Value |
|---|---|
| Client name | PixelRush Arena |
| Contact | Mina Torres, Product Lead |
| Company type | Fictional online arcade portal |
| Location | Austin, Texas |
| Project type | Responsive front end website prototype |
| Target user | Players browsing free arcade style games |
| Website title | PixelRush Arena |

## 3. Input Files Provided

The seller will receive these files:

| Folder | File Name | Purpose |
|---|---|---|
| data | pixelrush_colour_palette.png | Colour reference for the website |
| data | pixelrush_desktop_layout_reference.png | Desktop layout reference |
| data | pixelrush_mobile_layout_reference.png | Mobile layout reference |
| resources | game_catalog_seed.json | Source data for the game cards |
| resources | leaderboard_seed.json | Source data for the leaderboard |
| resources | news_cards_seed.json | Source data for the news cards |
| resources | site_copy_reference.md | Text content for the home page |

The seller must use the supplied JSON files as the source for games, leaderboard rows, and news cards.

## 4. Technical Stack

- Build the website as a React 18 project using Vite.
- Use plain CSS for styling.
- Do not use paid templates.
- Do not use a backend service.
- Do not use a database connection.
- Do not use external game embeds.
- The website must run with npm install followed by npm run dev.

## 5. Website Pages and Sections

The website must include these views:

1. Home view with hero headline, hero subheading, primary call to action, featured game cards, and footer.
2. Games view with 12 game cards loaded from game_catalog_seed.json.
3. Leaderboard view with 10 rows loaded from leaderboard_seed.json.
4. Community news view with 3 news cards loaded from news_cards_seed.json.
5. Contact section with a fictional email address and contact message.

The website navigation must include Home, Games, Leaderboard, Community, and Contact.

## 6. Game Library Requirements

- Each game card must show title, genre, player count, rating, difficulty, status, and short description.
- The Games view must include a search input that filters cards by title.
- The Games view must include genre filter buttons for Action, Puzzle, Racing, and Strategy.
- Each game card must include a Details button.
- Clicking a Details button must open a modal with the selected game title, genre, player count, rating, difficulty, status, and description.
- The modal must include a visible close button.

## 7. Visual Style Requirements

- Use the colours shown in pixelrush_colour_palette.png with plus or minus 5 percent RGB variance.
- The visual style must use dark panels, bright accent buttons, rounded cards, and arcade inspired spacing.
- The website must not use casino imagery.
- The website must not use slot machine imagery.
- The website must not use poker chip imagery.
- The website must not use real money betting imagery.
- Use image alt text for every visual element that is not decorative.

## 8. Responsive Layout Requirements

- At 1366 px width the layout must show a horizontal navigation bar.
- At 1366 px width the featured game card grid must show 4 cards per row.
- At 390 px width the layout must show stacked content.
- At 390 px width the game card grid must show 1 card per row.
- At 390 px width the navigation must collapse into a menu button.
- No text may overflow outside its card at 390 px width.

## 9. Accessibility Requirements

- Every interactive button must have a visible focus state.
- The search input must have a text label.
- The modal close control must be reachable by keyboard tab navigation.
- Page text must use a contrast ratio of at least 4.5 to 1 against its background.
- The website must not autoplay sound.

## 10. Required Delivery Folder Structure

The seller must submit one ZIP file named:

```text
PixelRush_OnlineGamingWebsite_v1.zip
```

The ZIP file must contain this folder structure:

```text
PixelRush_OnlineGamingWebsite/
├── 01_SourceCode/
│   ├── package.json
│   ├── index.html
│   ├── vite.config.js
│   ├── src/
│   │   ├── main.jsx
│   │   ├── App.jsx
│   │   ├── styles.css
│   │   └── data/
│   │       ├── games.json
│   │       ├── leaderboard.json
│   │       └── news.json
│   └── public/
│       └── assets/
├── 02_Documentation/
│   └── README.md
└── 03_Preview/
    ├── PixelRush_DesktopHome_v1.png
    └── PixelRush_MobileHome_v1.png
```

## 11. README Requirements

The README.md file must include these sections in this order:

1. Project name
2. Setup steps
3. Run command
4. Build command
5. Data source notes
6. Feature list
7. Responsive notes
8. Scope limitations

## 12. Preview Screenshot Requirements

- PixelRush_DesktopHome_v1.png must show the home view at 1366 px width.
- PixelRush_MobileHome_v1.png must show the home view at 390 px width.
- Both preview screenshots must show the hero section.
- Both preview screenshots must show at least one game card.

## 13. Scope Boundaries

- Do not create a backend service.
- Do not create a database connection.
- Do not create account registration.
- Do not create a payment flow.
- Do not add gambling content.
- Do not add real money betting content.
- Do not embed playable third party games.
- Do not deliver more than the requested package files.

## 14. Final Deliverables Checklist

The seller must deliver:

1. PixelRush_OnlineGamingWebsite_v1.zip
2. Root folder named PixelRush_OnlineGamingWebsite
3. Source code folder named 01_SourceCode
4. Documentation folder named 02_Documentation
5. Preview folder named 03_Preview
6. README.md
7. PixelRush_DesktopHome_v1.png
8. PixelRush_MobileHome_v1.png
