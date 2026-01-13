<!DOCTYPE html>
<html lang="de">
<head>
  <meta charset="UTF-8" />
  <title>Annis Tag ✨</title>

  <meta name="viewport" content="width=device-width, initial-scale=1" />

  <!-- Tailwind -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- React -->
  <script crossorigin src="https://unpkg.com/react@18/umd/react.development.js"></script>
  <script crossorigin src="https://unpkg.com/react-dom@18/umd/react-dom.development.js"></script>

  <!-- Babel -->
  <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>

  <!-- Lucide -->
  <script src="https://unpkg.com/lucide@latest"></script>
</head>

<body class="bg-gradient-to-br from-pink-100 via-purple-100 to-blue-100">
<div id="root"></div>

<script type="text/babel">

const { useState, useEffect } = React;
const {
  Check, Star, Plus, X, ChevronUp, ChevronDown,
  Sparkles, Sun, Moon, Coffee, Target
} = lucideReact;

const STORAGE_KEY = "annis-day-app-v2";
const RESET_HOUR = 4;

/* 🕓 Tages-ID */
const getDayKey = () => {
  const d = new Date();
  if (d.getHours() < RESET_HOUR) d.setDate(d.getDate() - 1);
  return d.toISOString().slice(0, 10);
};

function AnnisDayApp() {

  const [state, setState] = useState(() => {
    const saved = localStorage.getItem(STORAGE_KEY);
    if (!saved) {
      return freshDay();
    }
    const parsed = JSON.parse(saved);
    if (parsed.dayKey !== getDayKey()) {
      return freshDay(parsed.history);
    }
    return parsed;
  });

  function freshDay(history = []) {
    return {
      dayKey: getDayKey(),
      phase: "morning",
      currentStep: 0,
      completedSteps: [],
      goals: [],
      points: 0,
      isHungry: null,
      sportDone: false,
      history
    };
  }

  useEffect(() => {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
  }, [state]);

  const set = (u) => setState(p => ({ ...p, ...u }));

  const morningRoutine = [
    { id: 1, text: '☀️ Aufstehen', points: 5 },
    { id: 2, text: '🛏️ Bett machen', points: 10 },
    { id: 3, text: '💧 Wasser trinken', points: 5 },
    { id: 4, text: '🤸‍♀️ Bewegung', points: 15 },
    { id: 5, text: '🚿 Duschen', points: 10 },
    { id: 6, text: '🥐 Frühstück', points: 10 },
    { id: 7, text: '🪥 Zähneputzen', points: 10 }
  ];

  const eveningRoutine = [
    { id: 1, text: '🎵 Musik an', points: 5 },
    { id: 2, text: '🧹 Aufräumen', points: 15 },
    { id: 3, text: '🪥 Zähneputzen', points: 10 },
    { id: 4, text: '✨ Hautpflege', points: 10 },
    { id: 5, text: '🌙 Gute Nacht', points: 20 }
  ];

  const routine = state.phase === "evening" ? eveningRoutine : morningRoutine;

  const completeStep = () => {
    const step = routine[state.currentStep];
    if (!step) return;

    const nextStep = state.currentStep + 1;
    let nextPhase = state.phase;

    if (nextStep >= routine.length) {
      if (state.phase === "morning") nextPhase = "goals";
      if (state.phase === "evening") nextPhase = "complete";
    }

    set({
      points: state.points + step.points,
      completedSteps: [...state.completedSteps, step.id],
      currentStep: nextPhase === state.phase ? nextStep : 0,
      phase: nextPhase,
      completedSteps: nextPhase !== state.phase ? [] : [...state.completedSteps, step.id]
    });
  };

  const addGoal = (text, priority) => {
    set({
      goals: [...state.goals, {
        id: Date.now(),
        text,
        priority,
        completed: false
      }]
    });
  };

  const completeGoal = (id) => {
    const updated = state.goals.map(g =>
      g.id === id ? { ...g, completed: true } : g
    );
    set({
      goals: updated,
      points: state.points + 20
    });
  };

  const finishDay = () => {
    const newHistory = [
      ...state.history.filter(h => h.dayKey !== state.dayKey),
      { dayKey: state.dayKey, points: state.points }
    ].slice(-7);

    set(freshDay(newHistory));
  };

  return (
    <div className="min-h-screen p-4 max-w-xl mx-auto">
      <div className="bg-white/80 rounded-2xl p-4 shadow">
        <div className="flex justify-between items-center mb-3">
          <h1 className="text-2xl font-bold">✨ Annis Tag</h1>
          <div className="flex items-center gap-1 font-bold">
            <Star className="text-yellow-500 fill-yellow-500" />
            {state.points}
          </div>
        </div>

        {state.phase === "morning" || state.phase === "evening" ? (
          <div className="space-y-2">
            {routine.map((s, i) => (
              <div key={s.id}
                className={`p-3 rounded-xl border ${
                  i === state.currentStep ? "bg-pink-100" : "opacity-40"
                }`}>
                {s.text}
                {i === state.currentStep && (
                  <button
                    onClick={completeStep}
                    className="block mt-2 bg-pink-400 text-white px-3 py-1 rounded"
                  >
                    Erledigt +{s.points}
                  </button>
                )}
              </div>
            ))}
          </div>
        ) : null}

        {state.phase === "goals" && (
          <div className="space-y-2">
            <h2 className="font-bold">🎯 Tagesziele</h2>
            {state.goals.map(g => (
              <div key={g.id} className="flex justify-between">
                <span className={g.completed ? "line-through" : ""}>{g.text}</span>
                {!g.completed && (
                  <button onClick={() => completeGoal(g.id)}>✔️</button>
                )}
              </div>
            ))}
            <button
              onClick={() => addGoal("Beispielziel", 1)}
              className="bg-purple-400 text-white px-3 py-1 rounded"
            >
              + Ziel hinzufügen
            </button>
            <button
              onClick={() => set({ phase: "evening" })}
              className="block w-full mt-2 bg-indigo-400 text-white py-2 rounded"
            >
              Abendroutine starten
            </button>
          </div>
        )}

        {state.phase === "complete" && (
          <div className="text-center">
            <h2 className="text-xl font-bold mb-2">🌟 Tag geschafft!</h2>
            <p className="mb-3">{state.points} Punkte</p>
            <button
              onClick={finishDay}
              className="bg-pink-400 text-white px-4 py-2 rounded"
            >
              Neuer Tag
            </button>
          </div>
        )}

        {/* 📊 Wochenstatistik */}
        {state.history.length > 0 && (
          <div className="mt-4 border-t pt-3 text-sm">
            <h3 className="font-bold mb-1">📊 Letzte 7 Tage</h3>
            {state.history.map(h => (
              <div key={h.dayKey} className="flex justify-between">
                <span>{h.dayKey}</span>
                <span>{h.points} ⭐</span>
              </div>
            ))}
          </div>
        )}

      </div>
    </div>
  );
}

ReactDOM.createRoot(document.getElementById("root")).render(<AnnisDayApp />);
</script>
</body>
</html>
