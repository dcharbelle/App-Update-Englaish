# App-Update-Englaish
Want to level up in english
import { useState, useEffect, useRef } from "react";

const WEEKS = [
  { week: 1, theme: "Self-introduction & career story", focus: "Tell your story clearly" },
  { week: 2, theme: "Finance & banking vocabulary", focus: "Build your professional lexicon" },
  { week: 3, theme: "Describing data & analysis", focus: "Explain your technical work" },
  { week: 4, theme: "Compliance & risk concepts", focus: "Master your domain in English" },
  { week: 5, theme: "Small talk & networking", focus: "Break the ice confidently" },
  { week: 6, theme: "Job interviews (part 1)", focus: "Answer behavioral questions" },
  { week: 7, theme: "Job interviews (part 2)", focus: "Handle tough questions" },
  { week: 8, theme: "Presentations & pitches", focus: "Structure your ideas out loud" },
  { week: 9, theme: "Emails & written comms", focus: "Professional written English" },
  { week: 10, theme: "Negotiation & assertiveness", focus: "Speak up and hold your ground" },
  { week: 11, theme: "Cultural codes (UK/SG/CA)", focus: "Read the room in each country" },
  { week: 12, theme: "Mock interview & review", focus: "Full simulation + confidence check" },
];

const DAILY_PLAN = [
  { slot: "0–10 min", activity: "Vocabulary sprint", icon: "⚡", desc: "10 new words in context — finance, compliance or daily life. Active recall, not passive reading." },
  { slot: "10–25 min", activity: "Listening input", icon: "🎧", desc: "Podcast or YouTube clip at natural speed. BBC Business Daily, Planet Money, or a TED Talk on your weekly theme." },
  { slot: "25–45 min", activity: "Speaking practice", icon: "🗣️", desc: "The core block. Speak out loud — monologue, dialogue simulation, or AI conversation. No silent reading." },
  { slot: "45–55 min", activity: "Shadowing", icon: "🔁", desc: "Pick one 60-second clip from your listening session. Replay and speak along, matching rhythm and intonation." },
  { slot: "55–60 min", activity: "Reflection journal", icon: "📓", desc: "3 sentences in English: what you learned, one mistake you made, one phrase you want to reuse tomorrow." },
];

const SPEAKING_PROMPTS = {
  beginner: [
    "Tell me about yourself in 2 minutes — who you are, what you studied, and what you're looking for.",
    "Describe your role at BNP Paribas. What did you do day-to-day?",
    "Why do you want to work abroad? What's driving that decision?",
    "What does 'compliance' mean to you? Explain it as if to someone outside finance.",
    "Describe a challenge you faced at work and how you resolved it.",
  ],
  intermediate: [
    "Walk me through a data project you led — what was the business problem, your approach, and the outcome.",
    "What's the difference between operational risk and compliance risk?",
    "If you had to pitch yourself to a London fintech in 90 seconds, what would you say?",
    "Describe a moment when you had to explain something technical to a non-technical stakeholder.",
    "What do you know about MiFID II, and why does it matter for asset managers?",
  ],
  advanced: [
    "You're in a networking event in Singapore. Someone asks: 'So what brings you here?' — go.",
    "You're interviewing for a Compliance Analyst role at Standard Chartered. 'Tell me your biggest weakness.' Answer without underselling yourself.",
    "Explain the DORA regulation to a CTO who has never heard of it.",
    "A colleague disagrees with your risk assessment. How do you handle that conversation professionally?",
    "You have 3 minutes to present your career trajectory to a panel. Go.",
  ],
};

const VOCAB_SETS = [
  { word: "due diligence", definition: "The process of thoroughly investigating a company or individual before a transaction.", example: "We conducted due diligence on the new client before onboarding." },
  { word: "regulatory compliance", definition: "Adherence to laws, regulations, and guidelines relevant to a business.", example: "The team ensured full regulatory compliance before the product launch." },
  { word: "risk appetite", definition: "The level of risk an organization is willing to accept in pursuit of its objectives.", example: "The board reviewed the firm's risk appetite framework annually." },
  { word: "onboarding", definition: "The process of integrating a new client or employee into a system or organization.", example: "KYC checks are mandatory during client onboarding." },
  { word: "flag (verb)", definition: "To identify and draw attention to an issue or concern.", example: "The analyst flagged a suspicious transaction for review." },
  { word: "stakeholder", definition: "Any party with an interest in the outcome of a project or organization.", example: "We presented the findings to key stakeholders last Thursday." },
  { word: "benchmark", definition: "A standard or reference point used for comparison.", example: "Our performance was benchmarked against industry peers." },
  { word: "streamline", definition: "To make a process more efficient by simplifying or eliminating steps.", example: "Automation helped us streamline the reporting workflow." },
  { word: "leverage (verb)", definition: "To use something to maximum advantage.", example: "We leveraged our existing data infrastructure to cut costs." },
  { word: "mitigate", definition: "To reduce the severity or impact of something negative.", example: "Controls were put in place to mitigate operational risk." },
];

const RESOURCES = [
  { category: "🎧 Podcasts", items: ["BBC Business Daily (daily, 15 min)", "Planet Money (storytelling + economics)", "The Compliance Podcast (niche + professional)", "6 Minute English – BBC (vocabulary focus)"] },
  { category: "📺 YouTube", items: ["TED Talks (subtitles ON then OFF)", "English with Lucy (pronunciation)", "BBC Learning English (free, structured)", "Wall Street English (finance vocabulary)"] },
  { category: "📱 Apps", items: ["Anki (flashcards for vocabulary)", "Speechling (speaking feedback)", "Elsa Speak (pronunciation AI)", "HelloTalk (language exchange)"] },
  { category: "💬 Practice", items: ["iTalki – find a tutor for 1-on-1 sessions", "Tandem – language exchange partners", "Reddit r/languagelearning – community support", "Write & Improve by Cambridge (writing feedback)"] },
];

const s = {
  page: { fontFamily: "'Inter', sans-serif", background: "#0f0f17", minHeight: "100vh", color: "#e8e6f0" },
  header: { background: "linear-gradient(135deg, #1a1a2e 0%, #16213e 50%, #0f3460 100%)", padding: "28px 20px 20px", borderBottom: "1px solid #2a2a4a" },
  headerInner: { maxWidth: 720, margin: "0 auto" },
  eyebrow: { fontSize: 11, letterSpacing: 3, color: "#7c6fd4", textTransform: "uppercase", marginBottom: 6 },
  h1: { margin: 0, fontSize: 26, fontWeight: 700, color: "#fff", letterSpacing: -0.5 },
  accent: { color: "#a78bfa" },
  subhead: { margin: "6px 0 0", color: "#9ca3af", fontSize: 13 },
  tabBar: { background: "#13131f", borderBottom: "1px solid #2a2a4a", overflowX: "auto" },
  tabInner: { maxWidth: 720, margin: "0 auto", display: "flex" },
  tab: (active) => ({ background: "none", border: "none", padding: "13px 16px", cursor: "pointer", fontSize: 13, fontWeight: 500, whiteSpace: "nowrap", color: active ? "#a78bfa" : "#6b7280", borderBottom: active ? "2px solid #a78bfa" : "2px solid transparent" }),
  body: { maxWidth: 720, margin: "0 auto", padding: "20px 14px" },
  card: { background: "#1a1a2e", border: "1px solid #2a2a4a", borderRadius: 12, padding: 18 },
  btn: (col) => ({ background: col || "#7c6fd4", border: "none", borderRadius: 8, padding: "9px 18px", color: "#fff", fontSize: 13, fontWeight: 600, cursor: "pointer" }),
  ghost: { background: "#1a1a2e", border: "1px solid #2a2a4a", borderRadius: 8, padding: "9px 16px", color: "#9ca3af", fontSize: 13, cursor: "pointer" },
  textarea: { width: "100%", minHeight: 90, background: "#0f0f17", border: "1px solid #2a2a4a", borderRadius: 8, padding: 12, color: "#e8e6f0", fontSize: 13, resize: "vertical", boxSizing: "border-box", fontFamily: "inherit" },
  label: { fontSize: 11, color: "#7c6fd4", textTransform: "uppercase", letterSpacing: 2, marginBottom: 8 },
  muted: { fontSize: 13, color: "#9ca3af" },
};

export default function EnglishCoach() {
  const [tab, setTab] = useState("program");
  const [currentWeek, setCurrentWeek] = useState(1);
  const [difficulty, setDifficulty] = useState("beginner");
  const [promptIndex, setPromptIndex] = useState(0);
  const [timer, setTimer] = useState(0);
  const [timerActive, setTimerActive] = useState(false);
  const [vocabIndex, setVocabIndex] = useState(0);
  const [vocabFlipped, setVocabFlipped] = useState(false);
  const [userInput, setUserInput] = useState("");
  const [chatHistory, setChatHistory] = useState([]);
  const [aiLoading, setAiLoading] = useState(false);
  const [journalEntry, setJournalEntry] = useState("");
  const [journalFeedback, setJournalFeedback] = useState("");
  const [journalLoading, setJournalLoading] = useState(false);
  const [chatMessages, setChatMessages] = useState([]);
  const [chatInput, setChatInput] = useState("");
  const [chatLoading, setChatLoading] = useState(false);
  const [chatStarted, setChatStarted] = useState(false);
  const chatEndRef = useRef(null);
  const timerRef = useRef(null);

  useEffect(() => {
    if (timerActive) timerRef.current = setInterval(() => setTimer(t => t + 1), 1000);
    else clearInterval(timerRef.current);
    return () => clearInterval(timerRef.current);
  }, [timerActive]);

  useEffect(() => {
    chatEndRef.current?.scrollIntoView({ behavior: "smooth" });
  }, [chatMessages]);

  const fmt = (s) => `${Math.floor(s / 60).toString().padStart(2, "0")}:${(s % 60).toString().padStart(2, "0")}`;

  const newPrompt = () => {
    const p = SPEAKING_PROMPTS[difficulty];
    setPromptIndex(Math.floor(Math.random() * p.length));
    setTimer(0); setTimerActive(false);
    setUserInput(""); setChatHistory([]);
  };

  // Speaking feedback
  const askFeedback = async () => {
    if (!userInput.trim()) return;
    setAiLoading(true);
    const prompt = SPEAKING_PROMPTS[difficulty][promptIndex];
    const hist = [...chatHistory, { role: "user", content: userInput }];
    setChatHistory(hist);
    setUserInput("");
    try {
      const res = await fetch("https://api.anthropic.com/v1/messages", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          model: "claude-sonnet-4-20250514",
          max_tokens: 1000,
          system: `Tu es un coach d'anglais professionnel pour Dura, une française d'origine béninoise, niveau B2, qui prépare une carrière internationale en conformité/risques financiers (asset management, banque). Elle a travaillé chez BNP Paribas (reporting réglementaire BCE/Banque de France, contrôle permanent) et vise des postes à Londres ou Singapour.

Le prompt speaking donné : "${prompt}"

Ta mission :
- Donne un feedback chaleureux, précis, actionnable EN FRANÇAIS (pour les nuances)
- ✅ 2-3 points forts avec exemples précis tirés de sa réponse
- 🔧 2-3 améliorations concrètes (vocabulaire, structure, registre, fluidité)
- 💬 2 reformulations alternatives qu'elle peut réutiliser
- 🚀 Termine par une encouragement court + une question de suivi EN ANGLAIS pour continuer la conversation
- Sois direct, pas condescendant. Elle est intelligente et veut du concret.`,
          messages: hist,
        }),
      });
      const data = await res.json();
      const reply = data.content?.[0]?.text || "Erreur — réessaie.";
      setChatHistory([...hist, { role: "assistant", content: reply }]);
    } catch {
      setChatHistory([...hist, { role: "assistant", content: "❌ Erreur de connexion. Vérifie ta connexion et réessaie." }]);
    }
    setAiLoading(false);
  };

  // Free conversation chat
  const startChat = async () => {
    setChatStarted(true);
    setChatLoading(true);
    const sys = `You are an English conversation partner for Dura, a French-speaking professional (Beninese origin, B2 English, Paris-based) preparing for international finance/compliance careers. She has experience at BNP Paribas in regulatory reporting and compliance, and is targeting roles in London or Singapore.

Your role: engage her in natural, professional English conversation. 
- Start with a warm, natural opener suited to Week ${currentWeek}: "${WEEKS[currentWeek - 1].theme}"
- Keep sentences clear but don't oversimplify — she's B2
- Gently correct major errors inline (e.g. "you could also say: '...'") without interrupting flow
- Ask follow-up questions to keep conversation going
- Stay professional but warm`;
    try {
      const res = await fetch("https://api.anthropic.com/v1/messages", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          model: "claude-sonnet-4-20250514",
          max_tokens: 300,
          system: sys,
          messages: [{ role: "user", content: "Hello, I'm ready to practice!" }],
        }),
      });
      const data = await res.json();
      const reply = data.content?.[0]?.text || "Hello! Ready to practice?";
      setChatMessages([
        { role: "user", content: "Hello, I'm ready to practice!" },
        { role: "assistant", content: reply, sys },
      ]);
    } catch {
      setChatMessages([{ role: "assistant", content: "Connection error. Please try again.", sys: "" }]);
    }
    setChatLoading(false);
  };

  const sendChat = async () => {
    if (!chatInput.trim() || chatLoading) return;
    const msg = chatInput.trim();
    setChatInput("");
    const sys = `You are an English conversation partner for Dura, a French-speaking professional (Beninese origin, B2 English, Paris-based) preparing for international finance/compliance careers. She has experience at BNP Paribas in regulatory reporting and compliance, targeting roles in London or Singapore. Topic: Week ${currentWeek} — "${WEEKS[currentWeek - 1].theme}". Engage naturally, correct gently, keep the conversation flowing with follow-up questions.`;
    const hist = [...chatMessages.map(m => ({ role: m.role, content: m.content })), { role: "user", content: msg }];
    setChatMessages(prev => [...prev, { role: "user", content: msg }]);
    setChatLoading(true);
    try {
      const res = await fetch("https://api.anthropic.com/v1/messages", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ model: "claude-sonnet-4-20250514", max_tokens: 400, system: sys, messages: hist }),
      });
      const data = await res.json();
      const reply = data.content?.[0]?.text || "...";
      setChatMessages(prev => [...prev, { role: "assistant", content: reply }]);
    } catch {
      setChatMessages(prev => [...prev, { role: "assistant", content: "❌ Connection error." }]);
    }
    setChatLoading(false);
  };

  // Journal feedback
  const analyzeJournal = async () => {
    if (!journalEntry.trim()) return;
    setJournalLoading(true);
    setJournalFeedback("");
    try {
      const res = await fetch("https://api.anthropic.com/v1/messages", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          model: "claude-sonnet-4-20250514",
          max_tokens: 600,
          system: `Tu es un coach d'anglais écrit pour Dura (B2, professionnelle francophone, contexte finance/conformité). Elle vient d'écrire son journal de progression en anglais. Analyse son texte :
- ✅ Ce qui est bien : grammaire, vocabulaire, structure
- 🔧 2-3 corrections ciblées avec explication courte
- 💡 1-2 formulations plus naturelles / professionnelles
- Donne le score global /10 pour ce niveau B2
Réponds en français, de façon concise et encourageante.`,
          messages: [{ role: "user", content: journalEntry }],
        }),
      });
      const data = await res.json();
      setJournalFeedback(data.content?.[0]?.text || "Erreur.");
    } catch {
      setJournalFeedback("❌ Erreur de connexion.");
    }
    setJournalLoading(false);
  };

  const tabs = [
    { id: "program", label: "📅 Programme" },
    { id: "daily", label: "⏱️ Plan quotidien" },
    { id: "speaking", label: "🗣️ Speaking" },
    { id: "conversation", label: "💬 Conversation" },
    { id: "vocab", label: "⚡ Vocabulaire" },
    { id: "resources", label: "📚 Ressources" },
  ];

  return (
    <div style={s.page}>
      <div style={s.header}>
        <div style={s.headerInner}>
          <div style={s.eyebrow}>Your personal coach</div>
          <h1 style={s.h1}>Speak English <span style={s.accent}>with confidence</span></h1>
          <p style={s.subhead}>Programme 12 semaines · B2 → C1 · Focus oral & expression professionnelle</p>
        </div>
      </div>

      <div style={s.tabBar}>
        <div style={s.tabInner}>
          {tabs.map(t => (
            <button key={t.id} onClick={() => setTab(t.id)} style={s.tab(tab === t.id)}>{t.label}</button>
          ))}
        </div>
      </div>

      <div style={s.body}>

        {/* PROGRAMME */}
        {tab === "program" && (
          <div>
            <p style={{ ...s.muted, marginBottom: 16 }}>Clique sur une semaine pour la sélectionner. Le programme est progressif.</p>
            <div style={{ display: "grid", gap: 8 }}>
              {WEEKS.map(w => (
                <div key={w.week} onClick={() => setCurrentWeek(w.week)} style={{
                  background: currentWeek === w.week ? "linear-gradient(135deg, #2d1b69, #1e3a5f)" : "#1a1a2e",
                  border: `1px solid ${currentWeek === w.week ? "#7c6fd4" : "#2a2a4a"}`,
                  borderRadius: 10, padding: "12px 16px", cursor: "pointer",
                  display: "flex", alignItems: "center", gap: 14,
                }}>
                  <div style={{ width: 34, height: 34, borderRadius: "50%", flexShrink: 0, background: currentWeek === w.week ? "#7c6fd4" : "#2a2a4a", display: "flex", alignItems: "center", justifyContent: "center", fontSize: 12, fontWeight: 700, color: currentWeek === w.week ? "#fff" : "#6b7280" }}>W{w.week}</div>
                  <div style={{ flex: 1 }}>
                    <div style={{ fontSize: 14, fontWeight: 600, color: currentWeek === w.week ? "#e8e6f0" : "#c4b5fd" }}>{w.theme}</div>
                    <div style={{ fontSize: 12, color: "#6b7280", marginTop: 2 }}>{w.focus}</div>
                  </div>
                  {w.week <= 4 && <div style={{ fontSize: 11, color: "#4ade80", background: "#052e16", padding: "2px 8px", borderRadius: 20 }}>Fondations</div>}
                  {w.week >= 5 && w.week <= 8 && <div style={{ fontSize: 11, color: "#fbbf24", background: "#1c1001", padding: "2px 8px", borderRadius: 20 }}>Professionnel</div>}
                  {w.week >= 9 && <div style={{ fontSize: 11, color: "#a78bfa", background: "#1e1338", padding: "2px 8px", borderRadius: 20 }}>Avancé</div>}
                </div>
              ))}
            </div>
            {currentWeek && (
              <div style={{ marginTop: 16, background: "linear-gradient(135deg,#1e1338,#0f1f3d)", border: "1px solid #4c3d8a", borderRadius: 12, padding: 18 }}>
                <div style={s.label}>Semaine {currentWeek} sélectionnée</div>
                <div style={{ fontSize: 16, fontWeight: 600, color: "#e8e6f0" }}>{WEEKS[currentWeek - 1].theme}</div>
                <div style={{ fontSize: 13, color: "#9ca3af", marginTop: 4 }}>{WEEKS[currentWeek - 1].focus}</div>
                <button onClick={() => setTab("conversation")} style={{ ...s.btn(), marginTop: 14, fontSize: 13 }}>
                  Pratiquer cette semaine en conversation →
                </button>
              </div>
            )}
          </div>
        )}

        {/* DAILY PLAN */}
        {tab === "daily" && (
          <div>
            <div style={{ ...s.card, marginBottom: 16 }}>
              <div style={{ ...s.label }}>Règle d'or</div>
              <p style={{ margin: 0, fontSize: 14, color: "#e8e6f0", lineHeight: 1.6 }}>
                <strong style={{ color: "#a78bfa" }}>Parle à voix haute.</strong> Le problème n'est pas ton niveau — c'est la confiance. Le seul moyen d'améliorer l'expression orale, c'est de pratiquer l'expression orale. Lis moins, <em>parle plus</em>.
              </p>
            </div>
            <div style={{ display: "grid", gap: 10 }}>
              {DAILY_PLAN.map((slot, i) => (
                <div key={i} style={{ ...s.card, display: "flex", gap: 14 }}>
                  <div style={{ fontSize: 26, flexShrink: 0 }}>{slot.icon}</div>
                  <div>
                    <div style={{ display: "flex", alignItems: "center", gap: 10, marginBottom: 4 }}>
                      <span style={{ fontSize: 14, fontWeight: 600, color: "#e8e6f0" }}>{slot.activity}</span>
                      <span style={{ fontSize: 11, color: "#7c6fd4", background: "#1e1338", padding: "2px 8px", borderRadius: 20 }}>{slot.slot}</span>
                    </div>
                    <p style={{ margin: 0, fontSize: 13, color: "#9ca3af", lineHeight: 1.6 }}>{slot.desc}</p>
                  </div>
                </div>
              ))}
            </div>

            {/* Journal avec feedback IA */}
            <div style={{ marginTop: 20, ...s.card }}>
              <div style={{ fontSize: 14, fontWeight: 600, color: "#e8e6f0", marginBottom: 4 }}>📓 Journal du jour</div>
              <div style={{ fontSize: 12, color: "#6b7280", marginBottom: 10 }}>Écris 3 phrases en anglais : ce que tu as appris, une erreur, une phrase à réutiliser. L'IA te donnera un feedback écrit.</div>
              <textarea value={journalEntry} onChange={e => { setJournalEntry(e.target.value); setJournalFeedback(""); }}
                placeholder="Today I learned... / I made a mistake when... / A phrase I want to reuse: ..."
                style={s.textarea} />
              <button onClick={analyzeJournal} disabled={journalLoading || !journalEntry.trim()}
                style={{ ...s.btn(journalLoading ? "#2a2a4a" : "#7c6fd4"), marginTop: 10, opacity: !journalEntry.trim() ? 0.5 : 1 }}>
                {journalLoading ? "Analyse en cours…" : "✨ Analyser avec l'IA"}
              </button>
              {journalFeedback && (
                <div style={{ marginTop: 14, background: "#0f0f17", border: "1px solid #2a2a4a", borderRadius: 10, padding: 14 }}>
                  <div style={{ ...s.label, marginBottom: 8 }}>Feedback du coach</div>
                  <div style={{ fontSize: 13, color: "#e8e6f0", lineHeight: 1.7, whiteSpace: "pre-wrap" }}>{journalFeedback}</div>
                </div>
              )}
            </div>
          </div>
        )}

        {/* SPEAKING */}
        {tab === "speaking" && (
          <div>
            <div style={{ marginBottom: 16 }}>
              <div style={{ fontSize: 13, color: "#9ca3af", marginBottom: 8 }}>Niveau :</div>
              <div style={{ display: "flex", gap: 8 }}>
                {["beginner", "intermediate", "advanced"].map(d => (
                  <button key={d} onClick={() => { setDifficulty(d); setPromptIndex(0); setChatHistory([]); setUserInput(""); }} style={{
                    background: difficulty === d ? "#7c6fd4" : "#1a1a2e",
                    border: `1px solid ${difficulty === d ? "#7c6fd4" : "#2a2a4a"}`,
                    borderRadius: 8, padding: "8px 14px", cursor: "pointer",
                    color: difficulty === d ? "#fff" : "#9ca3af", fontSize: 13, fontWeight: 500,
                  }}>{d === "beginner" ? "Débutant" : d === "intermediate" ? "Intermédiaire" : "Avancé"}</button>
                ))}
              </div>
            </div>

            <div style={{ background: "linear-gradient(135deg,#1e1338,#0f1f3d)", border: "1px solid #4c3d8a", borderRadius: 12, padding: 20, marginBottom: 16 }}>
              <div style={s.label}>Speaking prompt</div>
              <p style={{ margin: 0, fontSize: 16, color: "#e8e6f0", lineHeight: 1.7, fontStyle: "italic" }}>
                "{SPEAKING_PROMPTS[difficulty][promptIndex]}"
              </p>
            </div>

            <div style={{ display: "flex", gap: 10, marginBottom: 16, alignItems: "center", flexWrap: "wrap" }}>
              <div style={{ fontSize: 26, fontWeight: 700, color: "#a78bfa", minWidth: 72 }}>{fmt(timer)}</div>
              <button onClick={() => setTimerActive(!timerActive)} style={{
                background: timerActive ? "#7c3d3d" : "#1e3a1e",
                border: `1px solid ${timerActive ? "#f87171" : "#4ade80"}`,
                borderRadius: 8, padding: "8px 14px", cursor: "pointer",
                color: timerActive ? "#f87171" : "#4ade80", fontSize: 13, fontWeight: 600,
              }}>{timerActive ? "⏸ Pause" : "▶ Démarrer"}</button>
              <button onClick={() => { setTimer(0); setTimerActive(false); }} style={s.ghost}>Reset</button>
              <button onClick={newPrompt} style={{ ...s.ghost, marginLeft: "auto", color: "#a78bfa" }}>Nouvelle question →</button>
            </div>

            <div style={{ ...s.card }}>
              <div style={{ fontSize: 12, color: "#6b7280", marginBottom: 10 }}>
                💡 Parle à voix haute d'abord. Ensuite, écris ce que tu as dit pour recevoir un feedback personnalisé de l'IA.
              </div>
              <textarea value={userInput} onChange={e => setUserInput(e.target.value)}
                placeholder="Write what you said or would say out loud..."
                style={s.textarea} />
              <button onClick={askFeedback} disabled={aiLoading || !userInput.trim()} style={{
                ...s.btn(aiLoading ? "#2a2a4a" : "#7c6fd4"), marginTop: 10, opacity: !userInput.trim() ? 0.5 : 1,
              }}>{aiLoading ? "Analyse en cours…" : "✨ Obtenir un feedback IA"}</button>

              {chatHistory.filter(m => m.role === "assistant").map((m, i) => (
                <div key={i} style={{ marginTop: 14, background: "#0f0f17", border: "1px solid #2a2a4a", borderRadius: 10, padding: 14 }}>
                  <div style={{ ...s.label, marginBottom: 8 }}>Feedback du coach</div>
                  <div style={{ fontSize: 13, color: "#e8e6f0", lineHeight: 1.7, whiteSpace: "pre-wrap" }}>{m.content}</div>
                </div>
              ))}
            </div>
          </div>
        )}

        {/* CONVERSATION LIBRE */}
        {tab === "conversation" && (
          <div>
            <div style={{ ...s.card, marginBottom: 14 }}>
              <div style={s.label}>Conversation libre · Semaine {currentWeek}</div>
              <div style={{ fontSize: 14, color: "#e8e6f0", fontWeight: 600 }}>{WEEKS[currentWeek - 1].theme}</div>
              <div style={{ fontSize: 12, color: "#6b7280", marginTop: 4 }}>
                L'IA joue le rôle d'un interlocuteur natif. Elle corrige tes erreurs doucement, en contexte. Parle librement en anglais.
              </div>
              {!chatStarted && (
                <button onClick={startChat} style={{ ...s.btn(), marginTop: 12 }}>
                  🚀 Démarrer la conversation
                </button>
              )}
            </div>

            {chatStarted && (
              <div>
                <div style={{ background: "#13131f", border: "1px solid #2a2a4a", borderRadius: 12, padding: 14, minHeight: 300, maxHeight: 420, overflowY: "auto", marginBottom: 12, display: "flex", flexDirection: "column", gap: 10 }}>
                  {chatMessages.map((m, i) => (
                    <div key={i} style={{ display: "flex", justifyContent: m.role === "user" ? "flex-end" : "flex-start" }}>
                      <div style={{
                        maxWidth: "82%", padding: "10px 14px", borderRadius: m.role === "user" ? "14px 14px 4px 14px" : "14px 14px 14px 4px",
                        background: m.role === "user" ? "#7c6fd4" : "#1a1a2e",
                        border: m.role === "user" ? "none" : "1px solid #2a2a4a",
                        fontSize: 13, color: "#e8e6f0", lineHeight: 1.6,
                      }}>{m.content}</div>
                    </div>
                  ))}
                  {chatLoading && (
                    <div style={{ display: "flex", justifyContent: "flex-start" }}>
                      <div style={{ background: "#1a1a2e", border: "1px solid #2a2a4a", borderRadius: "14px 14px 14px 4px", padding: "10px 16px", fontSize: 13, color: "#6b7280" }}>
                        <span style={{ animation: "pulse 1s infinite" }}>typing…</span>
                      </div>
                    </div>
                  )}
                  <div ref={chatEndRef} />
                </div>
                <div style={{ display: "flex", gap: 8 }}>
                  <input
                    value={chatInput}
                    onChange={e => setChatInput(e.target.value)}
                    onKeyDown={e => e.key === "Enter" && !e.shiftKey && sendChat()}
                    placeholder="Type in English… (Enter to send)"
                    style={{ flex: 1, background: "#1a1a2e", border: "1px solid #2a2a4a", borderRadius: 8, padding: "10px 14px", color: "#e8e6f0", fontSize: 13, fontFamily: "inherit", outline: "none" }}
                  />
                  <button onClick={sendChat} disabled={chatLoading || !chatInput.trim()} style={{ ...s.btn(), opacity: !chatInput.trim() ? 0.5 : 1, padding: "10px 18px" }}>
                    Send
                  </button>
                </div>
                <div style={{ marginTop: 10, display: "flex", justifyContent: "flex-end" }}>
                  <button onClick={() => { setChatMessages([]); setChatStarted(false); }} style={{ ...s.ghost, fontSize: 12 }}>
                    Nouvelle session
                  </button>
                </div>
              </div>
            )}
          </div>
        )}

        {/* VOCAB */}
        {tab === "vocab" && (
          <div>
            <p style={{ ...s.muted, marginBottom: 16 }}>Clique sur la carte pour révéler la définition. Puis prononce une phrase à voix haute avec ce mot.</p>
            <div onClick={() => setVocabFlipped(!vocabFlipped)} style={{
              background: vocabFlipped ? "linear-gradient(135deg,#1e3a1e,#0f2a1e)" : "linear-gradient(135deg,#1e1338,#0f1f3d)",
              border: `1px solid ${vocabFlipped ? "#4ade80" : "#4c3d8a"}`,
              borderRadius: 16, padding: 28, cursor: "pointer", minHeight: 160,
              display: "flex", flexDirection: "column", justifyContent: "center",
            }}>
              {!vocabFlipped ? (
                <>
                  <div style={{ ...s.label }}>Mot {vocabIndex + 1} / {VOCAB_SETS.length}</div>
                  <div style={{ fontSize: 24, fontWeight: 700, color: "#e8e6f0" }}>{VOCAB_SETS[vocabIndex].word}</div>
                  <div style={{ fontSize: 12, color: "#6b7280", marginTop: 12 }}>Clique pour voir la définition →</div>
                </>
              ) : (
                <>
                  <div style={{ fontSize: 11, color: "#4ade80", textTransform: "uppercase", letterSpacing: 2, marginBottom: 10 }}>Définition</div>
                  <div style={{ fontSize: 14, color: "#e8e6f0", lineHeight: 1.6, marginBottom: 12 }}>{VOCAB_SETS[vocabIndex].definition}</div>
                  <div style={{ fontSize: 13, color: "#9ca3af", fontStyle: "italic", borderLeft: "2px solid #4ade80", paddingLeft: 12 }}>"{VOCAB_SETS[vocabIndex].example}"</div>
                </>
              )}
            </div>
            <div style={{ display: "flex", gap: 10, marginTop: 14, justifyContent: "center" }}>
              <button onClick={() => { setVocabIndex(i => (i - 1 + VOCAB_SETS.length) % VOCAB_SETS.length); setVocabFlipped(false); }} style={s.ghost}>← Précédent</button>
              <button onClick={() => { setVocabIndex(i => (i + 1) % VOCAB_SETS.length); setVocabFlipped(false); }} style={s.btn()}>Suivant →</button>
            </div>
            <div style={{ marginTop: 20, ...s.card }}>
              <div style={{ fontSize: 14, fontWeight: 600, color: "#e8e6f0", marginBottom: 6 }}>💡 Exercice actif</div>
              <p style={{ margin: 0, fontSize: 13, color: "#9ca3af", lineHeight: 1.6 }}>
                Pour chaque mot, <strong style={{ color: "#a78bfa" }}>prononce une phrase à voix haute</strong> dans ton contexte professionnel. Ex : "During my time at BNP Paribas, I performed <em>due diligence</em> on..." — Ne lis pas, <em>parle</em>.
              </p>
            </div>
          </div>
        )}

        {/* RESOURCES */}
        {tab === "resources" && (
          <div>
            <p style={{ ...s.muted, marginBottom: 16 }}>Ressources sélectionnées pour ton profil B2 → C1, focus expression orale et anglais professionnel.</p>
            <div style={{ display: "grid", gap: 14 }}>
              {RESOURCES.map((r, i) => (
                <div key={i} style={s.card}>
                  <div style={{ fontSize: 14, fontWeight: 600, color: "#e8e6f0", marginBottom: 10 }}>{r.category}</div>
                  <div style={{ display: "grid", gap: 7 }}>
                    {r.items.map((item, j) => (
                      <div key={j} style={{ display: "flex", alignItems: "flex-start", gap: 8 }}>
                        <div style={{ width: 5, height: 5, borderRadius: "50%", background: "#7c6fd4", flexShrink: 0, marginTop: 6 }} />
                        <span style={{ fontSize: 13, color: "#c4b5fd" }}>{item}</span>
                      </div>
                    ))}
                  </div>
                </div>
              ))}
            </div>
            <div style={{ marginTop: 16, background: "linear-gradient(135deg,#1e1338,#0f1f3d)", border: "1px solid #4c3d8a", borderRadius: 12, padding: 18 }}>
              <div style={{ fontSize: 14, fontWeight: 600, color: "#e8e6f0", marginBottom: 6 }}>🎯 Conseil prioritaire</div>
              <p style={{ margin: 0, fontSize: 13, color: "#c4b5fd", lineHeight: 1.7 }}>
                À ton niveau B2, <strong>le plus gros levier c'est la pratique orale régulière avec feedback</strong>. Réserve 1 session iTalki par semaine avec un tuteur natif. 45 minutes de conversation guidée vaut plus que 5 heures d'application passive. Budget : ~15–25€/session.
              </p>
            </div>
          </div>
        )}

      </div>
    </div>
  );
}
