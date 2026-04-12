<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>ADA Character Height Calculator | Audit My Sign</title>
  <style>
    :root {
      --bg: #eef2f5;
      --card: #ffffff;
      --text: #1f2937;
      --muted: #5f6b7a;
      --line: #d5dce3;
      --primary: #0f6a70;
      --primary-dark: #0b5257;
      --soft: #edf7f7;
      --soft-border: #c9e4e4;
      --shadow: 0 18px 45px rgba(15, 23, 42, 0.10);
      --radius: 18px;
    }

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background:
        radial-gradient(circle at top left, #f7fafc 0%, var(--bg) 45%, #e7edf2 100%);
      color: var(--text);
      padding: 32px 18px;
    }

    .page {
      max-width: 860px;
      margin: 0 auto;
    }

    .card {
      background: var(--card);
      border: 1px solid rgba(15, 23, 42, 0.06);
      border-radius: var(--radius);
      box-shadow: var(--shadow);
      padding: 28px;
      position: relative;
      overflow: hidden;
    }

    .eyebrow {
      display: inline-block;
      font-size: 0.82rem;
      font-weight: 700;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      color: var(--primary);
      background: #e8f4f4;
      border: 1px solid #d6ecec;
      padding: 7px 10px;
      border-radius: 999px;
      margin-bottom: 14px;
    }

    h1 {
      margin: 0 0 12px 0;
      font-size: clamp(2rem, 4vw, 3rem);
      line-height: 1.1;
      max-width: 12ch;
    }

    .intro {
      font-size: 1.08rem;
      line-height: 1.6;
      color: var(--muted);
      max-width: 62ch;
      margin-bottom: 26px;
    }

    .tool-grid {
      display: grid;
      grid-template-columns: 1.2fr 0.8fr;
      gap: 26px;
      align-items: start;
    }

    .panel {
      background: #fbfcfd;
      border: 1px solid var(--line);
      border-radius: 16px;
      padding: 20px;
    }

    .panel 
