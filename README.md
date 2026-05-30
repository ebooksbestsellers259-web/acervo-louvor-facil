import { createFileRoute } from "@tanstack/react-router";
import {
  Check, Music, Folder, Wifi, WifiOff, BellOff, Infinity as InfinityIcon,
  Zap, Clock, ShieldCheck, PlayCircle, Smartphone, Car, Church, Home,
  Volume2, Search, HardDrive, HeartCrack,
} from "lucide-react";
import heroPhone from "@/assets/hero-phone.jpg";
import lifestyleHome from "@/assets/lifestyle-home.jpg";
import lifestyleCar from "@/assets/lifestyle-car.jpg";
import lifestyleChurch from "@/assets/lifestyle-church.jpg";
import t1 from "@/assets/testimonials/t1.jpeg";
import t2 from "@/assets/testimonials/t2.jpeg";
import t3 from "@/assets/testimonials/t3.png";
import t4 from "@/assets/testimonials/t4.jpeg";

export const Route = createFileRoute("/")({
  head: () => ({
    meta: [
      { title: "Acervo Gospel — +10 mil louvores organizados no seu celular" },
      { name: "description", content: "Mais de 10 mil louvores gospel organizados no Google Drive. Acesso imediato, vitalício e offline. Por apenas R$9,90." },
      { property: "og:title", content: "Acervo Gospel — +10 mil louvores no seu celular" },
      { property: "og:description", content: "Pare de perder louvores em pen drives. Tudo organizado no seu celular." },
      { property: "og:type", content: "website" },
    ],
  }),
  component: Index,
});

function Index() {
  return (
    <div className="min-h-screen bg-background text-foreground">
      <StickyBar />
      <Hero />
      <Pain />
      <Organized />
      <Listen />
      <HowReceive />
      <Testimonials />
      <WhatYouGet />
      <Price />
      <Footer />
    </div>
  );
}

/* -------- Sticky CTA -------- */
function StickyBar() {
  return (
    <div className="sticky top-0 z-50 bg-background/95 backdrop-blur border-b border-border">
      <div className="mx-auto flex max-w-5xl items-center justify-between gap-3 px-4 py-2.5 sm:py-3">
        <div className="flex items-center gap-2">
          <div className="flex h-8 w-8 items-center justify-center rounded-lg bg-primary/10">
            <Music className="h-4 w-4 text-primary" strokeWidth={2.4} />
          </div>
          <span className="font-display text-sm font-bold sm:text-base">Acervo Gospel</span>
        </div>
        <a
          href="#oferta"
          className="inline-flex items-center justify-center rounded-full bg-primary px-4 py-2.5 text-[11px] font-bold uppercase tracking-wide text-primary-foreground shadow-soft transition-all hover:bg-primary-deep sm:px-6 sm:text-sm"
        >
          Quero meu acervo agora
        </a>
      </div>
    </div>
  );
}

/* -------- Hero -------- */
function Hero() {
  return (
    <section className="px-4 pt-8 pb-12 sm:pt-14 sm:pb-20">
      <div className="mx-auto grid max-w-5xl items-center gap-10 md:grid-cols-2 md:gap-14">
        <div className="order-2 md:order-1">
          <span className="inline-flex items-center gap-1.5 rounded-full bg-primary/10 px-3 py-1 text-xs font-semibold text-primary-deep">
            <ShieldCheck className="h-3.5 w-3.5" /> Acesso vitalício • Pagamento único
          </span>
          <h1 className="mt-4 font-display text-[2rem] font-extrabold leading-[1.08] tracking-tight sm:text-5xl">
            Seu Acervo Gospel Agora Cabe na <span className="text-primary-deep">Palma da Sua Mão</span>
          </h1>
          <p className="mt-5 text-base leading-relaxed text-muted-foreground sm:text-lg">
            Pare de perder louvores em pen drives, playlists bagunçadas e músicas espalhadas. Agora você pode acessar mais de <strong className="text-foreground">10 MIL louvores organizados</strong> direto no seu celular.
          </p>
          <a
            href="#oferta"
            className="mt-6 inline-flex w-full items-center justify-center rounded-full bg-primary px-6 py-4 text-sm font-bold uppercase tracking-wide text-primary-foreground shadow-soft transition-all hover:bg-primary-deep sm:w-auto sm:text-base"
          >
            Quero meu acervo agora
          </a>
          <div className="mt-5 flex items-center gap-3">
            <div className="flex -space-x-2">
              {[t1, t2, t3, t4].map((src, i) => (
                <div key={i} className="h-7 w-7 overflow-hidden rounded-full border-2 border-background bg-muted">
                  <img src={src} alt="" className="h-full w-full object-cover" loading="lazy" />
                </div>
              ))}
            </div>
            <p className="text-xs text-muted-foreground sm:text-sm">
              <strong className="text-foreground">+5 mil pessoas</strong> já acessaram o acervo
            </p>
          </div>
        </div>

        <div className="order-1 md:order-2">
          <div className="relative mx-auto max-w-sm">
            <div className="absolute -inset-4 -z-10 rounded-[2.5rem] bg-primary/5 blur-2xl" />
            <img
              src={heroPhone}
              alt="Celular mostrando o Acervo Gospel organizado no Google Drive"
              width={1024}
              height={1024}
              className="w-full rounded-3xl shadow-soft"
            />
          </div>
        </div>
      </div>
    </section>
  );
}

/* -------- Pain -------- */
function Pain() {
  const pains = [
    { icon: HardDrive, text: "Perdeu pen drives cheios de músicas" },
    { icon: Clock, text: "Passa horas procurando louvores" },
    { icon: Search, text: "Não encontra aquele hino especial" },
    { icon: HeartCrack, text: "Tem músicas espalhadas em vários lugares" },
  ];
  return (
    <section className="bg-secondary/60 px-4 py-14 sm:py-20">
      <div className="mx-auto max-w-5xl">
        <h2 className="text-center font-display text-3xl font-extrabold sm:text-4xl">
          Você também passa por isso?
        </h2>
        <p className="mx-auto mt-3 max-w-xl text-center text-muted-foreground">
          A gente sabe como é frustrante. Você não está sozinho nessa.
        </p>
        <div className="mt-10 grid gap-4 sm:grid-cols-2">
          {pains.map(({ icon: Icon, text }) => (
            <div key={text} className="flex items-start gap-4 rounded-2xl border border-border bg-card p-5 shadow-card">
              <div className="flex h-11 w-11 shrink-0 items-center justify-center rounded-xl bg-secondary text-foreground/70">
                <Icon className="h-5 w-5" strokeWidth={1.8} />
              </div>
              <p className="pt-1.5 text-base font-medium leading-snug text-foreground">{text}</p>
            </div>
          ))}
        </div>
      </div>
    </section>
  );
}

/* -------- Organized -------- */
function Organized() {
  const cats = [
    "Hinos antigos clássicos",
    "Louvores atuais",
    "Lançamentos",
    "Músicas infantis",
    "Repertório ministerial",
    "Atualizações inclusas",
  ];
  return (
    <section className="px-4 py-14 sm:py-20">
      <div className="mx-auto grid max-w-5xl items-center gap-10 md:grid-cols-2">
        <div>
          <span className="inline-flex items-center gap-1.5 rounded-full bg-accent/10 px-3 py-1 text-xs font-semibold text-accent">
            <Folder className="h-3.5 w-3.5" /> Tudo no Google Drive
          </span>
          <h2 className="mt-3 font-display text-3xl font-extrabold leading-tight sm:text-4xl">
            Tudo organizado em um único lugar
          </h2>
          <p className="mt-4 text-base leading-relaxed text-muted-foreground">
            Eu fiz todo o trabalho duro pra você. Garimpei, organizei e reuni mais de <strong className="text-foreground">10 MIL músicas gospel</strong> entre hinos clássicos, louvores atuais, músicas infantis e lançamentos recentes.
          </p>
          <ul className="mt-6 grid gap-3 sm:grid-cols-2">
            {cats.map((c) => (
              <li key={c} className="flex items-center gap-2.5 rounded-xl bg-secondary px-3 py-2.5">
                <span className="flex h-5 w-5 shrink-0 items-center justify-center rounded-full bg-primary text-primary-foreground">
                  <Check className="h-3 w-3" strokeWidth={3} />
                </span>
                <span className="text-sm font-medium">{c}</span>
              </li>
            ))}
          </ul>
        </div>
        <div className="order-first md:order-last">
          <div className="relative mx-auto max-w-sm rounded-3xl border border-border bg-card p-5 shadow-soft">
            <img
              src={heroPhone}
              alt="Pastas do Google Drive organizadas"
              width={1024}
              height={1024}
              className="w-full rounded-2xl"
              loading="lazy"
            />
          </div>
        </div>
      </div>
    </section>
  );
}

/* -------- Listen anywhere -------- */
function Listen() {
  const places = [
    { icon: Car, label: "No carro", img: lifestyleCar },
    { icon: Home, label: "Em casa", img: lifestyleHome },
    { icon: Church, label: "Na igreja", img: lifestyleChurch },
  ];
  return (
    <section className="bg-secondary/60 px-4 py-14 sm:py-20">
      <div className="mx-auto max-w-5xl">
        <div className="text-center">
          <h2 className="font-display text-3xl font-extrabold sm:text-4xl">Ouça Onde Quiser</h2>
          <p className="mx-auto mt-3 max-w-xl text-muted-foreground">
            Leve seus louvores favoritos pra todo lugar — com ou sem internet.
          </p>
        </div>
        <div className="mt-10 grid gap-4 sm:grid-cols-3">
          {places.map(({ icon: Icon, label, img }) => (
            <div key={label} className="overflow-hidden rounded-2xl bg-card shadow-card">
              <div className="aspect-[4/3] overflow-hidden">
                <img src={img} alt={label} className="h-full w-full object-cover" loading="lazy" />
              </div>
              <div className="flex items-center gap-2.5 px-4 py-3.5">
                <Icon className="h-4 w-4 text-primary-deep" strokeWidth={2.2} />
                <span className="text-sm font-semibold">{label}</span>
              </div>
            </div>
          ))}
        </div>
        <div className="mt-5 grid gap-3 sm:grid-cols-2">
          <div className="flex items-center gap-3 rounded-2xl bg-card px-4 py-4 shadow-card">
            <Volume2 className="h-5 w-5 text-primary-deep" />
            <span className="text-sm font-medium">Tocar na caixa de som via Bluetooth</span>
          </div>
          <div className="flex items-center gap-3 rounded-2xl bg-card px-4 py-4 shadow-card">
            <WifiOff className="h-5 w-5 text-primary-deep" />
            <span className="text-sm font-medium">Ouvir offline, sem gastar internet</span>
          </div>
        </div>
      </div>
    </section>
  );
}

/* -------- How you receive -------- */
function HowReceive() {
  const items = [
    "Tutorial simples", "Vídeo explicativo", "Acesso imediato", "Compatível com qualquer celular",
  ];
  return (
    <section className="px-4 py-14 sm:py-20">
      <div className="mx-auto max-w-3xl">
        <div className="text-center">
          <h2 className="font-display text-3xl font-extrabold sm:text-4xl">Como Você Vai Receber?</h2>
          <p className="mx-auto mt-3 max-w-xl text-muted-foreground">
            Assim que o pagamento for confirmado, você recebe <strong className="text-foreground">acesso imediato</strong> ao acervo completo no Google Drive. Mesmo quem não entende muito de tecnologia consegue acessar facilmente.
          </p>
        </div>

        <div className="mt-8 overflow-hidden rounded-2xl border border-border bg-card shadow-soft">
          <div className="relative flex aspect-video items-center justify-center bg-gradient-to-br from-secondary to-secondary/40">
            <button className="group flex flex-col items-center gap-3 text-center">
              <span className="flex h-16 w-16 items-center justify-center rounded-full bg-primary text-primary-foreground shadow-soft transition-transform group-hover:scale-105">
                <PlayCircle className="h-9 w-9" strokeWidth={1.6} />
              </span>
              <span className="text-sm font-semibold text-muted-foreground">Vídeo explicativo</span>
            </button>
          </div>
        </div>

        <ul className="mt-6 grid gap-3 sm:grid-cols-2">
          {items.map((it) => (
            <li key={it} className="flex items-center gap-2.5 rounded-xl bg-secondary px-4 py-3">
              <span className="flex h-5 w-5 shrink-0 items-center justify-center rounded-full bg-primary text-primary-foreground">
                <Check className="h-3 w-3" strokeWidth={3} />
              </span>
              <span className="text-sm font-medium">{it}</span>
            </li>
          ))}
        </ul>
      </div>
    </section>
  );
}

/* -------- Testimonials -------- */
function Testimonials() {
  const imgs = [t1, t2, t3, t4];
  return (
    <section className="bg-secondary/60 px-4 py-14 sm:py-20">
      <div className="mx-auto max-w-5xl">
        <div className="text-center">
          <h2 className="font-display text-3xl font-extrabold sm:text-4xl">
            O Que As Pessoas Estão Dizendo
          </h2>
          <p className="mx-auto mt-3 max-w-xl text-muted-foreground">
            Depoimentos reais de quem já está usando o acervo todos os dias.
          </p>
        </div>
        <div className="mt-10 columns-1 gap-4 sm:columns-2 lg:columns-2 [&>*]:mb-4 [&>*]:break-inside-avoid">
          {imgs.map((src, i) => (
            <figure key={i} className="overflow-hidden rounded-2xl border border-border bg-card p-2 shadow-card">
              <img src={src} alt={`Depoimento de cliente ${i + 1}`} className="w-full rounded-xl" loading="lazy" />
            </figure>
          ))}
        </div>
      </div>
    </section>
  );
}

/* -------- What you get -------- */
function WhatYouGet() {
  const items = [
    { icon: Music, label: "+10.000 músicas gospel" },
    { icon: Folder, label: "Google Drive organizado" },
    { icon: InfinityIcon, label: "Acesso vitalício" },
    { icon: WifiOff, label: "Funciona offline" },
    { icon: BellOff, label: "Sem anúncios" },
    { icon: Wifi, label: "Atualizações inclusas" },
    { icon: Zap, label: "Acesso imediato" },
    { icon: Smartphone, label: "Qualquer celular" },
  ];
  return (
    <section className="px-4 py-14 sm:py-20">
      <div className="mx-auto max-w-5xl">
        <h2 className="text-center font-display text-3xl font-extrabold sm:text-4xl">
          O Que Você Vai Receber
        </h2>
        <div className="mt-10 grid grid-cols-2 gap-3 sm:grid-cols-4">
          {items.map(({ icon: Icon, label }) => (
            <div key={label} className="flex flex-col items-center rounded-2xl border border-border bg-card p-5 text-center shadow-card">
              <div className="flex h-12 w-12 items-center justify-center rounded-xl bg-primary/10 text-primary-deep">
                <Icon className="h-5 w-5" strokeWidth={2.2} />
              </div>
              <p className="mt-3 text-sm font-semibold leading-snug">{label}</p>
            </div>
          ))}
        </div>
      </div>
    </section>
  );
}

/* -------- Price -------- */
function Price() {
  return (
    <section id="oferta" className="px-4 py-14 sm:py-20">
      <div className="mx-auto max-w-2xl">
        <div className="overflow-hidden rounded-3xl border-2 border-primary/30 bg-card shadow-soft">
          <div className="bg-primary px-6 py-3 text-center">
            <p className="text-xs font-bold uppercase tracking-widest text-primary-foreground">
              Oferta por tempo limitado
            </p>
          </div>
          <div className="px-6 py-10 text-center sm:px-10 sm:py-12">
            <h2 className="font-display text-2xl font-extrabold sm:text-3xl">
              Acervo Gospel Completo
            </h2>
            <p className="mt-2 text-sm text-muted-foreground">+10.000 louvores organizados • Acesso vitalício</p>

            <div className="my-7 flex flex-col items-center gap-1">
              <span className="text-base text-price-strike line-through">De R$ 197,00</span>
              <span className="text-sm font-semibold text-muted-foreground">por apenas</span>
              <div className="flex items-baseline gap-1">
                <span className="font-display text-2xl font-bold text-price-now">R$</span>
                <span className="font-display text-7xl font-extrabold leading-none text-price-now sm:text-8xl">9,90</span>
              </div>
              <span className="mt-1 text-sm font-semibold text-foreground">Pagamento único</span>
            </div>

            <a
              href="#oferta"
              className="block w-full animate-pulse-soft rounded-2xl bg-primary px-6 py-5 text-base font-extrabold uppercase tracking-wide text-primary-foreground shadow-soft transition-all hover:bg-primary-deep sm:text-lg"
            >
              Garantir meu acervo agora
            </a>

            <p className="mt-4 flex items-center justify-center gap-1.5 text-xs text-muted-foreground">
              <ShieldCheck className="h-4 w-4 text-primary-deep" />
              Acesso liberado imediatamente após o pagamento
            </p>

            <div className="mt-6 rounded-xl bg-secondary px-4 py-3">
              <p className="text-xs font-medium text-warm-ink sm:text-sm">
                ⚠ Essa condição promocional pode sair do ar a qualquer momento.
              </p>
            </div>

            <div className="mt-6 flex flex-wrap items-center justify-center gap-x-5 gap-y-2 text-[11px] font-medium text-muted-foreground sm:text-xs">
              <span className="flex items-center gap-1"><ShieldCheck className="h-3.5 w-3.5" /> Compra 100% segura</span>
              <span className="flex items-center gap-1"><Zap className="h-3.5 w-3.5" /> Acesso imediato</span>
              <span className="flex items-center gap-1"><InfinityIcon className="h-3.5 w-3.5" /> Vitalício</span>
            </div>
          </div>
        </div>
      </div>
    </section>
  );
}

/* -------- Footer -------- */
function Footer() {
  return (
    <footer className="border-t border-border bg-secondary/40 px-4 py-8">
      <div className="mx-auto max-w-5xl text-center text-xs text-muted-foreground">
        <p className="font-semibold text-foreground">Acervo Gospel</p>
        <p className="mt-1">© {new Date().getFullYear()} — Todos os direitos reservados.</p>
        <p className="mx-auto mt-3 max-w-md">
          Este produto não tem vínculo com Google Drive, Facebook ou qualquer plataforma mencionada.
        </p>
      </div>
    </footer>
  );
} 
@import "tailwindcss" source(none);
@source "../src";
@import "tw-animate-css";

@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&family=Plus+Jakarta+Sans:wght@600;700;800&display=swap');

@custom-variant dark (&:is(.dark *));

@theme inline {
  --radius-sm: calc(var(--radius) - 4px);
  --radius-md: calc(var(--radius) - 2px);
  --radius-lg: var(--radius);
  --radius-xl: calc(var(--radius) + 4px);
  --radius-2xl: calc(var(--radius) + 8px);
  --radius-3xl: calc(var(--radius) + 12px);
  --radius-4xl: calc(var(--radius) + 16px);
  --color-background: var(--background);
  --color-foreground: var(--foreground);
  --color-card: var(--card);
  --color-card-foreground: var(--card-foreground);
  --color-popover: var(--popover);
  --color-popover-foreground: var(--popover-foreground);
  --color-primary: var(--primary);
  --color-primary-foreground: var(--primary-foreground);
  --color-secondary: var(--secondary);
  --color-secondary-foreground: var(--secondary-foreground);
  --color-muted: var(--muted);
  --color-muted-foreground: var(--muted-foreground);
  --color-accent: var(--accent);
  --color-accent-foreground: var(--accent-foreground);
  --color-destructive: var(--destructive);
  --color-destructive-foreground: var(--destructive-foreground);
  --color-border: var(--border);
  --color-input: var(--input);
  --color-ring: var(--ring);
  --color-ring-offset-background: var(--background);
  --color-chart-1: var(--chart-1);
  --color-chart-2: var(--chart-2);
  --color-chart-3: var(--chart-3);
  --color-chart-4: var(--chart-4);
  --color-chart-5: var(--chart-5);
  --color-sidebar: var(--sidebar);
  --color-sidebar-foreground: var(--sidebar-foreground);
  --color-sidebar-primary: var(--sidebar-primary);
  --color-sidebar-primary-foreground: var(--sidebar-primary-foreground);
  --color-sidebar-accent: var(--sidebar-accent);
  --color-sidebar-accent-foreground: var(--sidebar-accent-foreground);
  --color-sidebar-border: var(--sidebar-border);
  --color-sidebar-ring: var(--sidebar-ring);
}

:root {
  --radius: 0.75rem;
  /* Brand: clean Brazilian gospel landing — off-white + WhatsApp green */
  --background: oklch(0.985 0.004 95);
  --foreground: oklch(0.22 0.015 250);
  --card: oklch(1 0 0);
  --card-foreground: oklch(0.22 0.015 250);
  --popover: oklch(1 0 0);
  --popover-foreground: oklch(0.22 0.015 250);
  --primary: oklch(0.68 0.17 145);
  --primary-foreground: oklch(1 0 0);
  --primary-deep: oklch(0.55 0.15 145);
  --secondary: oklch(0.96 0.005 95);
  --secondary-foreground: oklch(0.22 0.015 250);
  --muted: oklch(0.955 0.005 95);
  --muted-foreground: oklch(0.48 0.012 250);
  --accent: oklch(0.55 0.13 235);
  --accent-foreground: oklch(1 0 0);
  --destructive: oklch(0.58 0.22 27);
  --destructive-foreground: oklch(1 0 0);
  --border: oklch(0.91 0.008 95);
  --input: oklch(0.91 0.008 95);
  --ring: oklch(0.68 0.17 145);
  --price-strike: oklch(0.55 0.012 250);
  --price-now: oklch(0.45 0.18 145);
  --warm-ink: oklch(0.32 0.018 60);
  --chart-1: oklch(0.68 0.17 145);
  --chart-2: oklch(0.55 0.13 235);
  --chart-3: oklch(0.7 0.12 80);
  --chart-4: oklch(0.6 0.15 30);
  --chart-5: oklch(0.5 0.08 250);
  --sidebar: oklch(0.985 0.004 95);
  --sidebar-foreground: oklch(0.22 0.015 250);
  --sidebar-primary: oklch(0.68 0.17 145);
  --sidebar-primary-foreground: oklch(1 0 0);
  --sidebar-accent: oklch(0.96 0.005 95);
  --sidebar-accent-foreground: oklch(0.22 0.015 250);
  --sidebar-border: oklch(0.91 0.008 95);
  --sidebar-ring: oklch(0.68 0.17 145);

  --font-display: 'Plus Jakarta Sans', system-ui, sans-serif;
  --font-body: 'Inter', system-ui, sans-serif;
  --shadow-soft: 0 4px 24px -8px oklch(0.22 0.015 250 / 0.12);
  --shadow-card: 0 2px 12px -4px oklch(0.22 0.015 250 / 0.08);
}

@layer base {
  * {
    border-color: var(--color-border);
  }

  html {
    scroll-behavior: smooth;
  }

  body {
    background-color: var(--color-background);
    color: var(--color-foreground);
    font-family: var(--font-body);
    -webkit-font-smoothing: antialiased;
  }

  h1, h2, h3, h4 {
    font-family: var(--font-display);
    letter-spacing: -0.02em;
  }
}

@layer utilities {
  .font-display { font-family: var(--font-display); }
  .shadow-soft { box-shadow: var(--shadow-soft); }
  .shadow-card { box-shadow: var(--shadow-card); }
  .text-price-strike { color: var(--price-strike); }
  .text-price-now { color: var(--price-now); }
  .bg-primary-deep { background-color: var(--primary-deep); }
  .hover\:bg-primary-deep:hover { background-color: var(--primary-deep); }

  @keyframes pulse-soft {
    0%, 100% { transform: scale(1); }
    50% { transform: scale(1.02); }
  }
  .animate-pulse-soft { animation: pulse-soft 2.4s ease-in-out infinite; }
}
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import {
  Outlet,
  Link,
  createRootRouteWithContext,
  useRouter,
  HeadContent,
  Scripts,
} from "@tanstack/react-router";
import { useEffect, type ReactNode } from "react";

import appCss from "../styles.css?url";
import { reportLovableError } from "../lib/lovable-error-reporting";

function NotFoundComponent() {
  return (
    <div className="flex min-h-screen items-center justify-center bg-background px-4">
      <div className="max-w-md text-center">
        <h1 className="text-7xl font-bold text-foreground">404</h1>
        <h2 className="mt-4 text-xl font-semibold text-foreground">Page not found</h2>
        <p className="mt-2 text-sm text-muted-foreground">
          The page you're looking for doesn't exist or has been moved.
        </p>
        <div className="mt-6">
          <Link
            to="/"
            className="inline-flex items-center justify-center rounded-md bg-primary px-4 py-2 text-sm font-medium text-primary-foreground transition-colors hover:bg-primary/90"
          >
            Go home
          </Link>
        </div>
      </div>
    </div>
  );
}

function ErrorComponent({ error, reset }: { error: Error; reset: () => void }) {
  console.error(error);
  const router = useRouter();
  useEffect(() => {
    reportLovableError(error, { boundary: "tanstack_root_error_component" });
  }, [error]);

  return (
    <div className="flex min-h-screen items-center justify-center bg-background px-4">
      <div className="max-w-md text-center">
        <h1 className="text-xl font-semibold tracking-tight text-foreground">
          This page didn't load
        </h1>
        <p className="mt-2 text-sm text-muted-foreground">
          Something went wrong on our end. You can try refreshing or head back home.
        </p>
        <div className="mt-6 flex flex-wrap justify-center gap-2">
          <button
            onClick={() => {
              router.invalidate();
              reset();
            }}
            className="inline-flex items-center justify-center rounded-md bg-primary px-4 py-2 text-sm font-medium text-primary-foreground transition-colors hover:bg-primary/90"
          >
            Try again
          </button>
          <a
            href="/"
            className="inline-flex items-center justify-center rounded-md border border-input bg-background px-4 py-2 text-sm font-medium text-foreground transition-colors hover:bg-accent"
          >
            Go home
          </a>
        </div>
      </div>
    </div>
  );
}

export const Route = createRootRouteWithContext<{ queryClient: QueryClient }>()({
  head: () => ({
    meta: [
      { charSet: "utf-8" },
      { name: "viewport", content: "width=device-width, initial-scale=1" },
      { title: "acervolouvor10milmusicas" },
      { name: "description", content: "Louvor na Palma offers a realistic, modern landing page for the Brazilian market, featuring a vast gospel music collection." },
      { name: "author", content: "Lovable" },
      { property: "og:title", content: "acervolouvor10milmusicas" },
      { property: "og:description", content: "Louvor na Palma offers a realistic, modern landing page for the Brazilian market, featuring a vast gospel music collection." },
      { property: "og:type", content: "website" },
      { name: "twitter:card", content: "summary" },
      { name: "twitter:site", content: "@Lovable" },
      { name: "twitter:title", content: "acervolouvor10milmusicas" },
      { name: "twitter:description", content: "Louvor na Palma offers a realistic, modern landing page for the Brazilian market, featuring a vast gospel music collection." },
      { property: "og:image", content: "https://pub-bb2e103a32db4e198524a2e9ed8f35b4.r2.dev/26f164ba-6a61-4f3e-8c0d-08994598f000/id-preview-17c33e23--945518ff-df87-46d8-967f-0418657dff98.lovable.app-1780084174579.png" },
      { name: "twitter:image", content: "https://pub-bb2e103a32db4e198524a2e9ed8f35b4.r2.dev/26f164ba-6a61-4f3e-8c0d-08994598f000/id-preview-17c33e23--945518ff-df87-46d8-967f-0418657dff98.lovable.app-1780084174579.png" },
    ],
    links: [
      {
        rel: "stylesheet",
        href: appCss,
      },
    ],
  }),
  shellComponent: RootShell,
  component: RootComponent,
  notFoundComponent: NotFoundComponent,
  errorComponent: ErrorComponent,
});

function RootShell({ children }: { children: ReactNode }) {
  return (
    <html lang="en">
      <head>
        <HeadContent />
      </head>
      <body>
        {children}
        <Scripts />
      </body>
    </html>
  );
}

function RootComponent() {
  const { queryClient } = Route.useRouteContext();

  return (
    <QueryClientProvider client={queryClient}>
      <Outlet />
    </QueryClientProvider>
  );
}
