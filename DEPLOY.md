# How to Share Your Manga Website

To share your website with someone in another country, you have two main options:

## Option 1: Deploy to Vercel (Recommended - Permanent)

This is the best way. It gives you a real URL (like `manga-paper.vercel.app`) that works forever, 24/7.

1.  **Create a GitHub Account**: Go to [github.com](https://github.com) and sign up if you haven't.
2.  **Push Your Code**:
    *   Create a new repository on GitHub named `manga-paper`.
    *   Run these commands in your terminal (I have already initialized git for you):
        ```bash
        git remote add origin https://github.com/YOUR_USERNAME/manga-paper.git
        git branch -M main
        git push -u origin main
        ```
3.  **Deploy on Vercel**:
    *   Go to [vercel.com](https://vercel.com) and sign up with GitHub.
    *   Click **"Add New Project"** > **"Import"** next to your `manga-paper` repository.
    *   Click **"Deploy"**.
    *   Wait ~1 minute, and you will get a live link to share!

## Option 2: Localtunnel (Fast - Temporary)

Use this if you just want to show someone *right now* without setting up accounts. The site only works while your computer is on.

1.  Keep your website running (`npm run dev`).
2.  Open a **new** terminal window.
3.  Run this command:
    ```bash
    npx localtunnel --port 3000
    ```
4.  It will give you a URL (like `https://heavy-zebra-45.loca.lt`).
5.  Send that URL to your friend. 
    *   *Note: They might see a warning page asking for a password or IP. Localtunnel sometimes requires them to enter the public IP of the host.*

## Option 3: Ngrok (Reliable - Temporary)

Better than Localtunnel but requires a free account.

1.  Go to [ngrok.com](https://ngrok.com) and sign up.
2.  Install ngrok.
3.  Run: `ngrok http 3000`
4.  Share the link it generates.
