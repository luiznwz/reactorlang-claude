🎨 Reactor Lang - ESPECIFICAÇÕES VISUAIS COMPLETAS
Use este arquivo como referência ao desenvolver com Claude Code CLI

📱 TELA 1: WELCOME / SPLASH
Layout Geral

Background: Gradiente linear vertical

Início (0%): #F5F3FF (roxo muito claro)
Meio (50%): #FAF5FF (rosa muito claro)
Fim (100%): #FEF3C7 (amarelo creme)
Ângulo: 180deg (top to bottom)



Elementos (Centralização Vertical)
1. Logo (40% do topo)
Container:
- Width: 120px
- Height: 120px
- Background: #9FE870 (verde limão)
- Border-radius: 60px (círculo perfeito)
- Border: 8px solid #FFFFFF
- Shadow: 0px 8px 24px rgba(159, 232, 112, 0.3)

Ícone dentro:
- Símbolo estilizado (bean/smile shape)
- Color: #166534 (verde escuro)
- Centralizado no círculo
2. Título Principal (Logo + 24px)
Text: "Miraa"
Font-family: Bold (System)
Font-size: 56px
Font-weight: 800
Color: #000000
Letter-spacing: -1px
Text-align: center
3. Tagline Linha 1 (Título + 12px)
Text: "seamless echoing"
Font-size: 18px
Font-weight: 400
Color: #374151
Text-align: center
Highlight na palavra "echoing": color #10B981 (verde)
4. Tagline Linha 2 (Linha 1 + 4px)
Text: "for effective language learning"
Font-size: 18px
Font-weight: 400
Color: #374151
Text-align: center
Highlight na palavra "learning": color #10B981 (verde)
5. Botão "Get Started" (80% da altura total)
Container:
- Position: Absolute bottom 80px
- Width: 90% (margin horizontal: 5%)
- Height: 56px
- Background: #FFFFFF
- Border-radius: 16px
- Shadow: 0px 4px 16px rgba(0, 0, 0, 0.08)

Text:
- "Get Started"
- Font-size: 18px
- Font-weight: 600
- Color: #000000
- Text-align: center

States:
- Pressed: opacity 0.7, scale 0.98
- Disabled: opacity 0.5
6. Copyright (Bottom 24px)
Text: "© 2025 myoland"
Font-size: 12px
Color: #9CA3AF
Text-align: center
Position: absolute bottom 24px

📱 TELA 2: LANGUAGE SELECTION (Native Language)
Layout

Background: Mesmo gradiente da Welcome
Header: "Showtime_" (com cursor piscante)
Subtitle: "choose your main language"

Header
Container:
- Padding-top: 100px (status bar + spacing)
- Padding-horizontal: 24px

Title:
- Text: "Showtime_" (inclui underscore animado)
- Font-size: 48px
- Font-weight: 800
- Color: #000000

Subtitle:
- Text: "choose your main language"
- Font-size: 18px
- Font-weight: 400
- Color: #374151
- Margin-top: 8px
Language Cards (ScrollView)
Container:
- Padding-horizontal: 24px
- Padding-top: 48px
- Gap: 16px entre cards

Card Individual:
- Width: 100%
- Height: 64px
- Background: #FFFFFF
- Border-radius: 16px
- Padding: 20px
- Shadow: 0px 2px 8px rgba(0, 0, 0, 0.06)
- Display: flex-row
- Align-items: center
- Justify-content: space-between

Card Text:
- Font-size: 20px
- Font-weight: 500
- Color: #000000
- Text example: "العربية", "Deutsch", "Español", "Filipino", etc.

Card States:
- Default: background #FFFFFF
- Pressed: background #F5F3FF, scale 0.98
- Selected: background #F5F3FF, border 2px #A78BFA
Lista de Idiomas (ordem)

العربية
Deutsch
Español
Filipino
Français
Bahasa Indonesia
日本語
한국어
Português
Русский
ไทย
Türkçe
Tiếng Việt
中文


📱 TELA 3: TARGET LANGUAGE SELECTION
Layout

Identico à tela anterior
Header: "Welcome" (sem cursor)
Subtitle: "choose the language you want to learn"

Language Cards
Cards maiores com nome em alfabeto nativo + tradução:
Card Structure:
- Height: 80px (maior que anterior)

Primary Text (alfabeto nativo):
- Font-size: 24px
- Font-weight: 600
- Color: #000000
- Example: "English", "日本語", "中文"

Secondary Text (tradução):
- Font-size: 16px
- Font-weight: 400
- Color: #6B7280
- Margin-top: 4px
- Example: "English", "Japanese", "Chinese"
Lista de Idiomas Alvo

English / English
日本語 / Japanese
中文 / Chinese
한국어 / Korean
Deutsch / German
Français / French
Español / Spanish
Italiano / Italian
Português / Portuguese


📱 TELA 4: SIGN IN
Layout

Background: Solid #000000 (preto total)
Theme: Dark com elementos verdes

Header
Close Button (top-left):
- Icon: X
- Size: 24px
- Color: #FFFFFF
- Padding: 16px
- Hit area: 48x48

Title (centered):
- Text: "Sign In"
- Font-size: 20px
- Font-weight: 600
- Color: #FFFFFF
- Position: absolute centered top 60px
Logo Section (Centralizado Verticalmente)
Logo Circle:
- Size: 120px
- Background: #9FE870
- Border-radius: 60px
- Margin-bottom: 24px

Brand Name:
- Text: "Miraa"
- Font-size: 48px
- Font-weight: 800
- Color: #FFFFFF
- Margin-bottom: 8px

Subtitle:
- Text: "Sign in Myoland Account"
- Font-size: 16px
- Font-weight: 400
- Color: #9CA3AF
Botões de Autenticação
Container:
- Position: absolute bottom 120px
- Width: 90%
- Gap: 16px

Botão 1 - Email (Primary):
- Background: #4D7C0F (verde escuro)
- Height: 56px
- Border-radius: 16px
- Icon: Email (esquerda)
- Text: "Sign in with Email"
- Font-size: 16px
- Font-weight: 600
- Color: #FFFFFF

Botão 2 - Google:
- Background: #FFFFFF
- Height: 56px
- Border-radius: 16px
- Icon: Google logo (esquerda)
- Text: "Sign in with Google"
- Color: #000000

Botão 3 - Apple:
- Background: #FFFFFF
- Height: 56px
- Border-radius: 16px
- Icon: Apple logo (esquerda)
- Text: "Sign in with Apple"
- Color: #000000
Footer
Text: "By signing in, you agree to our Privacy Policy and Terms of Use"
Font-size: 12px
Color: #9CA3AF
Text-align: center
Position: absolute bottom 48px
Links: "Privacy Policy" e "Terms of Use" em #9FE870

📱 TELA 5: VERIFY EMAIL
Layout

Background: #000000
Theme: Minimalista dark

Header
Back Button (top-left):
- Icon: Chevron left
- Color: #FFFFFF
- Size: 24px

Title (centered):
- Text: "Verify Email"
- Font-size: 20px
- Font-weight: 600
- Color: #FFFFFF
Form (Centralizado)
Email Input:
- Width: 90%
- Height: 56px
- Background: transparent
- Border: 1px solid #374151
- Border-radius: 16px
- Placeholder: "Please input email address"
- Placeholder-color: #6B7280
- Text-color: #FFFFFF
- Font-size: 16px
- Padding: 16px

Next Button:
- Margin-top: 24px
- Width: 90%
- Height: 56px
- Background: #4D7C0F (verde escuro)
- Border-radius: 16px
- Text: "Next"
- Font-size: 18px
- Font-weight: 600
- Color: #FFFFFF

States:
- Disabled (email vazio): opacity 0.5
- Active (email válido): opacity 1.0

📱 TELA 6: HOME (LISTA DE EPISÓDIOS)
Layout

Background: #FAFAF9 (light mode) / #0F0F14 (dark mode)
SafeArea: Respeitar notch e bottom bar

Header
Container:
- Height: 60px
- Background: transparent
- Padding-horizontal: 24px
- Flex-direction: row
- Align-items: center
- Justify-content: space-between

Logo/Title (left):
- Text: "Miraa"
- Font-size: 32px
- Font-weight: 800
- Color: #000000 (light) / #FFFFFF (dark)

Actions (right):
- Search icon: 24px, color #6B7280
- Add button: 48px circle, background #9FE870, icon + em #000000
- Margin-left: 12px
Episode Cards (FlatList)
Container:
- Padding: 24px
- Gap: 16px entre cards

Date Separator:
- Text: "2026-2-4" (formato ISO simplificado)
- Font-size: 14px
- Font-weight: 600
- Color: #65A30D (verde oliva)
- Margin-vertical: 8px

Episode Card:
- Width: 100%
- Height: 120px
- Background: #FFFFFF (light) / #1A1A24 (dark)
- Border-radius: 20px
- Padding: 16px
- Shadow: 0px 2px 12px rgba(0, 0, 0, 0.06)
- Flex-direction: row

Card Left (Podcast Info):
- Flex: 1

  Icon Container:
  - Size: 48px
  - Background: #F3F4F6
  - Border-radius: 24px
  - Icon: Podcast (waves)
  - Margin-bottom: 8px
  
  Duration:
  - Text: "33:22"
  - Font-size: 14px
  - Font-weight: 600
  - Color: #000000
  - Margin-bottom: 4px
  
  Title:
  - Text: "205 - Preposition Party wit..."
  - Font-size: 16px
  - Font-weight: 600
  - Color: #000000
  - Lines: 2 (ellipsis)

Card Right (Thumbnail):
- Size: 88px square
- Border-radius: 16px
- Image: Podcast cover
- Margin-left: 16px

📱 TELA 7: PLAYER
Layout

Background: #FAFAF9 (light) / #0F0F14 (dark)
Status: Full screen menos bottom player bar

Header
Back Button:
- Icon: Chevron left
- Size: 24px
- Color: #000000 / #FFFFFF
- Position: top-left, padding 16px

Title (centered):
- Text: Episode title (truncated)
- Font-size: 16px
- Font-weight: 600
- Max-width: 70%

Actions (top-right):
- Icon 1: Download cloud (se disponível)
- Icon 2: Menu (3 linhas horizontais)
- Gap: 12px
- Color: #000000 / #FFFFFF
Subtitle Display Area (Main)
Container:
- Height: 60% da tela
- Padding: 24px
- Justify-content: center
- Align-items: center

Subtitle Text:
- Font-size: 24px (ajustável nas configs)
- Font-weight: 500
- Color: #000000 / #FFFFFF
- Text-align: center
- Line-height: 1.6

Selected Word:
- Background: #DDD6FE (roxo claro highlight)
- Border-radius: 4px
- Padding: 2px 4px

Translation Below (se ativado):
- Font-size: 18px
- Color: #6B7280
- Margin-top: 12px
- Italic
Player Controls (Bottom Fixed)
Container:
- Position: absolute bottom 0
- Width: 100%
- Background: #FFFFFF / #1A1A24
- Border-top-left-radius: 24px
- Border-top-right-radius: 24px
- Padding: 24px
- Shadow: 0px -4px 24px rgba(0, 0, 0, 0.1)

Progress Bar:
- Height: 4px
- Background: #E5E7EB
- Active: #A78BFA (roxo)
- Thumb: 16px circle #A78BFA
- Margin-bottom: 16px

Time Display:
- Flex-direction: row
- Justify-content: space-between
- Font-size: 12px
- Color: #6B7280
- Current: "0:09"
- Total: "30:52"
- Margin-bottom: 24px

Control Buttons (Flex Row):
- Pin: Icon bookmark, 32px
- Explain: Icon sparkles, 32px  
- Repeat: Icon repeat, 32px
- Speed: Icon gauge, 32px, badge "1.0x"
- Play/Pause: Icon, 56px (maior), background #A78BFA circle

Button spacing: justify-content space-around
Icon color: #6B7280 (inactive) / #A78BFA (active)

📱 TELA 8: SETTINGS
Layout

Background: #FAFAF9 / #0F0F14
Header: "Settings" centralizado

Account Section
Header:
- Text: "Account"
- Font-size: 14px
- Font-weight: 600
- Color: #65A30D (verde oliva)
- Text-transform: uppercase
- Margin: 24px 24px 12px 24px

Account Card:
- Background: #FFFFFF / #1A1A24
- Border-radius: 20px
- Padding: 20px
- Margin-horizontal: 24px

Profile Row:
- Flex-direction: row
- Align-items: center
- Justify-content: space-between

  Avatar:
  - Size: 48px circle
  - Background: #9FE870
  - Icon ou inicial
  
  Info (flex: 1, margin-left: 16px):
  - Name: "Free Member"
  - Font-size: 18px, bold, color #000
  - Email: "luizrenan179@gmail.com"
  - Font-size: 14px, color #6B7280
  
  Chevron Right:
  - Size: 24px
  - Color: #9CA3AF

Quota Display (margin-top: 24px):
- Label row:
  - "Quota" (left, bold)
  - "Reset on 02/28 21:00" (right, small, gray)
  
- Progress bar:
  - Height: 8px
  - Background: #E5E7EB
  - Active: gradient #65A30D to #9FE870
  - Border-radius: 4px
  - Margin-top: 8px
  
- Remaining text:
  - "30 minutes left"
  - Font-size: 14px
  - Color: #6B7280
  - Margin-top: 8px
Upsell Card (Miraa Pro)
Container:
- Background: Gradiente linear
  - Colors: ['#E0E7FF', '#FEF3C7', '#FED7AA']
  - Angle: 135deg
- Border-radius: 20px
- Padding: 24px
- Margin: 16px 24px

Icon:
- Link/infinity icon
- Color: #65A30D
- Size: 32px

Title:
- Text: "Enroll Miraa Pro"
- Font-size: 20px
- Font-weight: 700
- Color: #000000

Subtitle:
- Text: "Unlock the full power with AI"
- Font-size: 14px
- Color: #6B7280
Settings List Items
Section Header:
- Text: "General"
- Style igual Account header

List Item:
- Height: 64px
- Background: #FFFFFF / #1A1A24
- Border-radius: 16px
- Padding: 16px
- Margin: 8px 24px
- Flex-direction: row
- Align-items: center

  Icon (left):
  - Size: 24px
  - Color: #6B7280
  - Margin-right: 16px
  
  Content (flex: 1):
  - Title: Font-size 16px, bold, color #000
  - Subtitle: Font-size 14px, color #6B7280
  
  Chevron (right):
  - Size: 20px
  - Color: #9CA3AF

Items:
1. App Language (ícone globo)
2. Subtitles Preferences (ícone CC)
3. App Theme (ícone palette)
4. Focus Mode (ícone eye)

📱 TELA 9: SUBTITLE SETTINGS (MODAL)
Modal Overlay

Background: rgba(0, 0, 0, 0.6)
Blur: 10px (se suportado)

Bottom Sheet
Container:
- Position: absolute bottom 0
- Width: 100%
- Background: #FFFFFF / #1A1A24
- Border-top-left-radius: 28px
- Border-top-right-radius: 28px
- Padding: 24px
- Max-height: 80% da tela

Handle (top):
- Width: 40px
- Height: 4px
- Background: #D1D5DB
- Border-radius: 2px
- Centered
- Margin-bottom: 24px

Title:
- Text: "No Subtitles?"
- Font-size: 24px
- Font-weight: 700
- Text-align: center
- Margin-bottom: 24px

Primary Button:
- Text: "Enable AI Subtitles"
- Background: #9FE870
- Height: 56px
- Border-radius: 16px
- Full width
- Font-size: 18px
- Font-weight: 600
- Color: #000000

Language Detection:
- Margin-top: 24px
- Label: "Language Detection"
- Value: "Auto"
- Dropdown style
- Font-size: 14px
- Color: #6B7280
Processing State
Progress Indicator:
- Width: 100%
- Height: 8px
- Background: #E5E7EB
- Active section: gradient verde
- Border-radius: 4px
- Animated (shimmer effect)

Status Text:
- "Preparing AI Subtitles"
- Font-size: 18px
- Font-weight: 600
- "In Process"
- Font-size: 14px
- Color: #6B7280

Helper Text:
- "You can leave this page and check the status later"
- Font-size: 14px
- Color: #9CA3AF
- Text-align: center

📱 TELA 10: LANGUAGE SETTINGS
Tabs
Container:
- Flex-direction: row
- Background: #FFFFFF / #1A1A24
- Border-radius: 12px
- Padding: 4px
- Margin: 16px 24px

Tab Button:
- Flex: 1
- Height: 44px
- Border-radius: 8px

Tab Inactive:
- Background: transparent
- Text-color: #6B7280

Tab Active:
- Background: #9FE870
- Text-color: #000000
- Font-weight: 600

Tabs: "General" | "Learning Features"
Settings Items (Learning Features)
Toggle Item:
- Height: 72px
- Flex-direction: row
- Align-items: center
- Justify-content: space-between
- Border-bottom: 1px solid #F3F4F6
- Padding-vertical: 16px

Label:
- Font-size: 16px
- Font-weight: 600
- Color: #000000 / #FFFFFF

Subtitle:
- Font-size: 14px
- Color: #6B7280
- Margin-top: 4px

Toggle Switch:
- Track-color-false: #D1D5DB
- Track-color-true: #65A30D
- Thumb-color: #FFFFFF
- iOS style

Items:
1. Romaji - "Show romaji on bottom"
2. Furigana - "Show furigana on top"
3. Part of Speech - "Show part of speech mark"
4. Semantic - "Show semantic bubble"
5. Gaya Engine - "Enable a more advanced Japanese analysis..."

📱 TELA 11: SUBTITLE IN-PLAYER
Subtitle Display
Container:
- Padding: 40px 24px
- Centered vertically

Current Subtitle (highlighted word):
- Font-size: 24px
- Line-height: 36px

Example from screenshot:
"Strange stuff? Like what? Aw, weird cooking videos, fake news stories,"

Word Selection:
- Selected word: "stories" 
- Background: #DDD6FE (roxo claro)
- Border-radius: 6px
- Padding: 4px 8px

Translation Below:
- Font-size: 18px
- Color: #6B7280
- Italic
- Text: "Coisas estranhas? Tipo o quê? Ah, vídeos de culinária bizarros, notícias falsas,"
Word Actions Menu (Bottom Sheet)
Trigger: Tap na palavra selecionada

Menu Items:
1. Copy
2. Copy Bilingual Subtitle
3. Retranslate
4. Edit Subtitle

Item Style:
- Height: 56px
- Icon left (24px)
- Text: 16px, medium
- Chevron right se tiver submenu

📱 TELA 12: IMPORT OPTIONS
Bottom Sheet
Title:
- "Import video or audio"
- Font-size: 20px
- Font-weight: 700

Subtitle:
- "Please select where you want to import the media from"
- Font-size: 14px
- Color: #6B7280

Options (4 cards):

Card Structure:
- Height: 88px
- Background: #FAFAF9 / #1A1A24
- Border: 1px solid #E5E7EB / #374151
- Border-radius: 16px
- Padding: 20px
- Margin-bottom: 12px
- Flex-direction: row
- Align-items: center

Icon:
- Size: 32px
- Color: #6B7280
- Margin-right: 16px

Title:
- Font-size: 18px
- Font-weight: 600
- Color: #000000 / #FFFFFF

Description:
- Font-size: 13px
- Color: #9CA3AF
- Margin-top: 4px

Options:
1. YouTube URL
   - Icon: Video camera
   - "Play the Youtube video in app without downloading it"

2. Local Media
   - Icon: Document
   - "Import the media file from your local storage without copying it"

3. Photo Album
   - Icon: Image
   - "Import the media file from your photo album"

4. Miraa Drop
   - Icon: Target/waves
   - "Drop materials between your nearby miraa devices"

📱 TELA 13: PRO UPGRADE (PAYWALL)
Header
Close Button (X, top-left)
Restore Button ("Restore", top-right)
Content
Logo Circle:
- Background: #9FE870
- Size: 100px
- Centered
- Margin-top: 60px

Title:
- "Miraa Pro"
- Font-size: 32px
- Font-weight: 800
- Centered
- Margin-top: 16px

Subtitle:
- "Unlock the full power with subscription"
- Font-size: 16px
- Color: #6B7280
- Centered
Features List
Container:
- Margin-top: 32px
- Gap: 16px

Feature Card:
- Background: #F9FAFB / #1A1A24
- Border-radius: 16px
- Padding: 20px
- Flex-direction: row
- Align-items: center

Icon (left):
- Size: 48px
- Background: #F5F3FF / #2D1B4E
- Border-radius: 12px
- Padding: 12px

Content:
- Title: "AI Assistant"
- Font-size: 16px, bold
- Description: "Analyzes grammar and facilitates more in-depth questioning"
- Font-size: 14px, color #6B7280

Features:
1. AI Assistant (ícone brain/stars)
2. AI Transcription (ícone text lines)
3. AI Translation (ícone languages)
Pricing Cards
Section Title:
- "Choose a plan"
- Font-size: 16px
- Font-weight: 600
- Margin: 32px 0 16px

Card Structure:
- Border-radius: 16px
- Padding: 20px
- Margin-bottom: 12px

Monthly Card:
- Background: #FFFFFF / #1A1A24
- Border: 2px solid #E5E7EB / #374151

Selected (Yearly):
- Background: #F5F3FF / #2D1B4E
- Border: 2px solid #A78BFA
- Check icon (top-right)
- Badge: "SAVE 30%" (verde, top-right)

Content:
- Radio button (left)
- Plan name: "Pro Monthly" / "Pro Yearly"
- Font-size: 18px, bold
- Details:
  - "Transcribe: 30 hours/month"
  - "Explain: Unlimited"
  - "Translation: Unlimited"
  - Font-size: 13px, color #6B7280
- Price (right): "R$29.9 / mo" (grande, roxo)
Purchase Button
Button:
- Background: #9FE870
- Height: 56px
- Border-radius: 16px
- Full width
- Text: "Purchase Now"
- Font-size: 18px
- Font-weight: 700
- Color: #000000

Footer Text:
- "Billed yearly at BRL 249.9. Cancel anytime."
- Font-size: 12px
- Color: #6B7280
- Centered
- Margin-top: 12px

Links:
- "Privacy Policy" | "Terms of Use"
- Font-size: 12px
- Color: #A78BFA
- Underline on press

🎨 COMPONENTES REUTILIZÁVEIS
Button Component
typescriptinterface ButtonProps {
  variant: 'primary' | 'secondary' | 'outline' | 'ghost';
  size: 'sm' | 'md' | 'lg';
  children: string;
  onPress: () => void;
  disabled?: boolean;
  fullWidth?: boolean;
  icon?: ReactNode;
}

Variants:
- primary: bg #A78BFA, text #FFFFFF
- secondary: bg #9FE870, text #000000  
- outline: border #A78BFA, text #A78BFA
- ghost: bg transparent, text #A78BFA

Sizes:
- sm: height 40px, font 14px, padding-x 16px
- md: height 48px, font 16px, padding-x 20px
- lg: height 56px, font 18px, padding-x 24px
Card Component
typescriptinterface CardProps {
  variant: 'elevated' | 'outlined' | 'filled';
  padding?: 'sm' | 'md' | 'lg';
  children: ReactNode;
}

Variants:
- elevated: shadow md, bg surface
- outlined: border 1px, no shadow
- filled: bg surfaceElevated, no border
Input Component
typescriptinterface InputProps {
  placeholder: string;
  value: string;
  onChangeText: (text: string) => void;
  type?: 'text' | 'email' | 'password';
  error?: string;
  leftIcon?: ReactNode;
  rightIcon?: ReactNode;
}

Style:
- Height: 56px
- Border-radius: 16px
- Border: 1px solid border color
- Focus: border-color primary
- Error: border-color error
- Padding: 16px

🌈 GRADIENTES ESPECÍFICOS
Onboarding Gradients
typescript// Welcome screen
const welcomeGradient = {
  colors: ['#F5F3FF', '#FAF5FF', '#FEF3C7'],
  start: { x: 0, y: 0 },
  end: { x: 0, y: 1 },
};

// Language selection (light variant)
const selectionGradient = {
  colors: ['#FAF5FF', '#FEF3C7', '#FECACA'],
  start: { x: 0, y: 0 },
  end: { x: 1, y: 1 },
};

// Dark mode welcome
const welcomeGradientDark = {
  colors: ['#1A1A24', '#2D1B4E', '#1F2937'],
  start: { x: 0, y: 0 },
  end: { x: 0, y: 1 },
};

📐 SPACING SYSTEM
typescriptexport const spacing = {
  // Base
  xs: 4,
  sm: 8,
  md: 12,
  base: 16,
  lg: 20,
  xl: 24,
  xxl: 32,
  xxxl: 48,
  
  // Specific
  screenPadding: 24,
  cardPadding: 20,
  buttonHeight: 56,
  inputHeight: 56,
  headerHeight: 60,
  tabBarHeight: 80,
} as const;

🎭 ANIMAÇÕES
Transitions
typescriptconst animations = {
  // Page transitions
  fadeIn: { duration: 300, easing: 'ease-out' },
  slideUp: { duration: 400, easing: 'spring' },
  
  // Button press
  buttonPress: { scale: 0.98, duration: 100 },
  
  // Card entry
  cardEntry: { 
    from: { opacity: 0, translateY: 20 },
    to: { opacity: 1, translateY: 0 },
    duration: 300,
    stagger: 50, // delay entre cards
  },
  
  // Modal
  modalSlideUp: {
    from: { translateY: 400 },
    to: { translateY: 0 },
    duration: 400,
    easing: 'spring',
  },
};
Loading States
typescript// Shimmer effect
const shimmer = {
  colors: [
    'rgba(167, 139, 250, 0.1)',
    'rgba(167, 139, 250, 0.3)',
    'rgba(167, 139, 250, 0.1)',
  ],
  duration: 1500,
};

// Spinner
const spinner = {
  color: '#A78BFA',
  size: 'large',
};

📱 RESPONSIVIDADE
Breakpoints
typescriptconst breakpoints = {
  sm: 375, // iPhone SE
  md: 414, // iPhone Pro
  lg: 768, // Tablets
};
Adaptive Sizing
typescript// Usar Dimensions para ajustes
import { Dimensions } from 'react-native';

const { width, height } = Dimensions.get('window');

// Font sizes adaptáveis
const adaptiveFontSize = (size: number) => {
  const baseWidth = 375;
  return (width / baseWidth) * size;
};

// Exemplo
fontSize: adaptiveFontSize(18)

🎯 DARK MODE IMPLEMENTATION
React Native Paper ou Context
typescript// ThemeContext.tsx
import React, { createContext, useState, useContext } from 'react';
import { useColorScheme } from 'react-native';

type Theme = 'light' | 'dark' | 'auto';

interface ThemeContextType {
  theme: Theme;
  setTheme: (theme: Theme) => void;
  colors: typeof lightColors | typeof darkColors;
  isDark: boolean;
}

const ThemeContext = createContext<ThemeContextType>(null!);

export const ThemeProvider = ({ children }) => {
  const systemTheme = useColorScheme();
  const [theme, setTheme] = useState<Theme>('auto');
  
  const isDark = theme === 'auto' 
    ? systemTheme === 'dark'
    : theme === 'dark';
  
  const colors = isDark ? darkColors : lightColors;
  
  return (
    <ThemeContext.Provider value={{ theme, setTheme, colors, isDark }}>
      {children}
    </ThemeContext.Provider>
  );
};

export const useTheme = () => useContext(ThemeContext);
Uso nos Componentes
typescriptconst MyComponent = () => {
  const { colors, isDark } = useTheme();
  
  return (
    <View style={{ backgroundColor: colors.background }}>
      <Text style={{ color: colors.text }}>Hello</Text>
    </View>
  );
};

🎨 ICONS
Biblioteca Recomendada
bashnpm install @expo/vector-icons
Icons Usados no App
typescriptimport { Ionicons, Feather, MaterialCommunityIcons } from '@expo/vector-icons';

const icons = {
  // Navigation
  home: <Ionicons name="home" size={24} />,
  podcast: <Ionicons name="radio" size={24} />,
  settings: <Ionicons name="settings" size={24} />,
  
  // Player
  play: <Ionicons name="play" size={32} />,
  pause: <Ionicons name="pause" size={32} />,
  repeat: <Ionicons name="repeat" size={24} />,
  speed: <Ionicons name="speedometer" size={24} />,
  
  // Actions
  download: <Ionicons name="cloud-download" size={24} />,
  search: <Ionicons name="search" size={24} />,
  add: <Ionicons name="add" size={24} />,
  close: <Ionicons name="close" size={24} />,
  back: <Ionicons name="chevron-back" size={24} />,
  
  // Features
  explain: <Ionicons name="sparkles" size={24} />,
  translate: <MaterialCommunityIcons name="translate" size={24} />,
  bookmark: <Ionicons name="bookmark" size={24} />,
  
  // Auth
  email: <Ionicons name="mail" size={20} />,
  google: <Ionicons name="logo-google" size={20} />,
  apple: <Ionicons name="logo-apple" size={20} />,
};

📸 SCREENSHOTS PARA GOOGLE PLAY
Requirements

Mínimo: 2 screenshots
Recomendado: 4-8 screenshots
Formato: JPEG ou PNG 24-bit
Tamanho: 16:9 ou 9:16 aspect ratio
Dimensões mínimas: 320px no lado menor

Screenshots Sugeridos

Welcome Screen - Mostra branding
Podcast Library - Mostra conteúdo
Player com Legendas - Feature principal
AI Explain - Diferencial
Settings/Features - Customização
Pro Features - Monetização

Como Capturar
bash# No emulador Android Studio
# Botão de câmera na sidebar

# Ou programaticamente
npx expo start
# Pressionar 's' para screenshot
Edição (Opcional)

Adicionar device frame: https://www.screely.com/
Adicionar texto explicativo
Usar Canva para templates profissionais


🔧 FERRAMENTAS ÚTEIS
Para Extrair Cores de Imagens

Usa o próprio Claude (eu!)
https://imagecolorpicker.com/
https://coolors.co/image-picker

Para Medir Espaçamentos

https://www.figma.com/ (free)
Importar screenshots e medir

Para Gerar Variações de Cor

https://coolors.co/gradient-maker
https://uigradients.com/


💡 TIPS PARA CLAUDE CODE CLI
Formato de Prompt Ideal
CONTEXTO:
Estou criando um clone do app Miraa em React Native + Expo.
Tema: Roxo claro (#A78BFA) no light mode, roxo escuro no dark mode.

REFERÊNCIAS:
[Cole as especificações visuais deste documento]

TAREFA:
Crie o componente WelcomeScreen.tsx que implementa a tela de welcome
seguindo EXATAMENTE as specs acima.

REQUISITOS TÉCNICOS:
- TypeScript
- Expo Linear Gradient para o background
- React Native Reanimated para animações
- SafeAreaView
- Responsive (funcionar em diferentes tamanhos de tela)

ESTRUTURA:
src/screens/WelcomeScreen.tsx
Dicas

Seja específico: Quanto mais detalhes, melhor
Cole specs completas: Não resuma, cole tudo
Peça TypeScript: Melhor autocomplete e type safety
Peça comentários: Para você entender o código depois
Teste incremental: Uma tela de cada vez


🚀 WORKFLOW RECOMENDADO
Opção A: Claude Web Gera → Você Usa
1. Peça no Claude Web (aqui):
   "Crie o componente X seguindo as specs acima"

2. Receba código completo

3. Cole no seu projeto

4. Use Claude Code CLI apenas para:
   - Bugs
   - Integração
   - Features sem UI (APIs, logic)
Opção B: Specs → Claude Code
1. Use este documento como referência

2. No Claude Code CLI, cole:
   "Leia o arquivo design-reference/DESIGN_SPECS.md
   e implemente [componente/tela específica]"

3. Claude Code gera baseado nas specs textuais

4. Teste e itere
Opção C: Híbrido (MELHOR)
1. Claude Web (aqui): Telas de UI complexas
   - Onboarding
   - Player
   - Settings

2. Claude Code CLI: Logic e integrações
   - Supabase setup
   - Audio player logic
   - API integrations
   - State management

3. Você: Cola tudo e conecta

📋 CHECKLIST DE DESIGN
Antes de Implementar

 Tema (light/dark) definido
 Cores primárias escolhidas
 Tipografia definida
 Componentes base criados
 Design tokens no código

Durante Implementação

 Seguir specs exatas
 Testar em light + dark mode
 Testar em telas pequenas e grandes
 Animações suaves (não bruscas)
 Loading states implementados

Depois de Implementar

 Screenshot para cada tela
 Teste de usabilidade
 Performance (60fps)
 Acessibilidade básica


🎯 PRÓXIMOS PASSOS
AGORA posso criar para você:
1️⃣ Código Completo das Telas de Onboarding
Componentes React Native prontos para usar:

WelcomeScreen.tsx
LanguageSelectionScreen.tsx
AuthScreen.tsx

2️⃣ Design Tokens Completo
Arquivo theme.ts com TODAS as cores, spacing, typography
3️⃣ Componentes Base
Button, Card, Input, Modal - Reutilizáveis
4️⃣ Prompts Otimizados para Claude Code
Prompts textuais prontos para copiar e colar no CLI
Qual você quer primeiro?
Recomendo: 1️⃣ + 2️⃣ para você ter uma base visual sólida para começar! 🚀