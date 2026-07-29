# SCSS-4
// ==========================================================
// 1. ABSTRACTS PAPKASI FAYLLARI
// ==========================================================

// --- scss/abstracts/_variables.scss ---
$color-primary: #3b82f6;
$color-secondary: #64748b;
$color-bg: #f8fafc;
$color-text: #0f172a;


// --- scss/abstracts/_mixins.scss ---
@mixin flex-center {
  display: flex;
  align-items: center;
  justify-content: center;
}


// --- scss/abstracts/_functions.scss ---
@function rem($px) {
  @return ($px / 16px) * 1rem;
}


// --- scss/abstracts/_index.scss (Barrel fayl) ---
@forward 'variables';
@forward 'mixins';
@forward 'functions';


// ==========================================================
// 2. BASE PAPKASI FAYLLARI
// ==========================================================

// --- scss/base/_reset.scss ---
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}


// --- scss/base/_index.scss ---
@forward 'reset';


// ==========================================================
// 3. COMPONENTS PAPKASI FAYLLARI
// ==========================================================

// --- scss/components/_button.scss ---
@use '../abstracts';

.btn-primary {
  background-color: abstracts.$color-primary;
  color: #ffffff;
  padding: abstracts.rem(12px) abstracts.rem(24px);
  border: none;
  border-radius: 6px;
  
  @include abstracts.flex-center;
}


// --- scss/components/_index.scss ---
@forward 'button';


// ==========================================================
// 4. LAYOUTS PAPKASI FAYLLARI
// ==========================================================

// --- scss/layouts/_header.scss ---
@use '../abstracts';

.header {
  background-color: abstracts.$color-bg;
  padding: abstracts.rem(16px);
}


// --- scss/layouts/_index.scss ---
@forward 'header';


// ==========================================================
// 5. PAGES PAPKASI FAYLLARI
// ==========================================================

// --- scss/pages/_home.scss ---
@use '../abstracts';

.hero-section {
  color: abstracts.$color-text;
}


// --- scss/pages/_index.scss ---
@forward 'home';


// ==========================================================
// 6. MAIN.SCSS (ASOSIY YO'NALTIRUVCHI FAYL)
// ==========================================================

// --- scss/main.scss ---
@use 'abstracts';
@use 'base';
@use 'components';
@use 'layouts';
@use 'pages';
