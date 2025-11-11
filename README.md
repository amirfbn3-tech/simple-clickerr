<!doctype html>
<html>
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Simple Clicker</title>
  <!-- Tailwind через CDN (для быстрого прототипа) -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Стили для мобильного удобства (можно убрать) -->
  <style>
    body { -webkit-font-smoothing:antialiased; -moz-osx-font-smoothing:grayscale; }
  </style>
</head>
<body class="bg-gray-900 min-h-screen flex items-center justify-center">
  <div id="root" class="w-full max-w-md p-4"></div>

  <!-- React & ReactDOM (UMD) -->
  <script crossorigin src="https://unpkg.com/react@18/umd/react.development.js"></script>
  <script crossorigin src="https://unpkg.com/react-dom@18/umd/react-dom.development.js"></script>
  <!-- Babel для JSX в CodePen -->
  <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>

  <!-- Наш код: вставляем в JS-панели как текст/babel, но в HTML-панели тоже работает -->
  <script type="text/babel">
    const { useState, useEffect } = React;

    function SimpleClicker() {
      const [mana, setMana] = useState(0);
      const [perClick] = useState(1);
      const [perSecond, setPerSecond] = useState(0);

      const [generators, setGenerators] = useState({
        book: { count: 0, cost: 10, mps: 0.2, name: "Книга маны" },
        tower: { count: 0, cost: 50, mps: 1, name: "Башня магии" }
      });

      // Автоген — 1 раз в секунду
      useEffect(() => {
        const id = setInterval(() => {
          
          setMana(prev => prev + perSecond);
        }, 1000);
        return () => clearInterval(id);
      }, [perSecond]);

      useEffect(() => {
        const total = Object.values(generators).reduce((s, g) => s + g.count * g.mps, 0);
        setPerSecond(total);
      }, [generators]);

      const handleClick = () => setMana(m => m + perClick);

      const buyGenerator = (key) => {
        setGenerators(prev => {
          const g = prev[key];
         
          if (!g) return prev;
          if (mana < g.cost) return prev;
     
          setMana(m => m - g.cost);
          return {
            ...prev,
            [key]: { ...g, count: g.count + 1, cost: Math.floor(g.cost * 1.2) }
          };
        });
      };

      return (
        <div className="bg-gray-800 rounded-xl shadow-lg p-6 text-white">
          <h1 className="text-center text-2xl font-bold text-purple-300 mb-4">Манастик — простой кликер</h1>

          <div className="bg-gray-700 rounded-lg p-4 mb-4 text-center">
            <div className="text-4xl font-extrabold text-blue-300">{Math.floor(mana)}</div>
            <div className="text-sm text-gray-300">мана</div>
            <div className="mt-2 text-green-300">+{perSecond.toFixed(1)} / сек</div>
          </div>

          <button
            onClick={handleClick}
            className="w-full bg-purple-500 hover:bg-purple-400 active:scale-95 transition transform rounded-lg py-4 text-xl font-bold mb-4"
          >
            +{perClick} маны
          </button>

          <div>
            <h2 className="text-lg font-semibold mb-2">Автогенераторы</h2>
            <div className="space-y-2">
              {Object.entries(generators).map(([key, g]) => (
                <button
                  key={key}
                  onClick={() => buyGenerator(key)}
                  disabled={mana < g.cost}
                  className={
                    "w-full p-3 rounded-lg flex justify-between items-center transition " +
                    (mana >= g.cost ? "bg-blue-600 hover:bg-blue-500" : "bg-gray-600 opacity-60 cursor-not-allowed")
                  }
                >
                  <div className="text-left">
                    <div className="font-bold">{g.name}</div>
                    <div className="text-xs text-gray-200">{g.mps} маны/сек • Куплено: {g.count}</div>
                  </div>
                  <div className="text-right">
                    <div className="font-bold text-yellow-300">{g.cost}</div>
                    <div className="text-xs text-gray-200">маны</div>
                  </div>
                </button>
              ))}
            </div>
          </div>
        </div>
      );
    }

  
    const root = ReactDOM.createRoot(document.getElementById('root'));
    root.render(<SimpleClicker />);
  </script>
</body>
</html>
