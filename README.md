import { useState } from "react"; import { Card, CardContent } from "@/components/ui/card"; import { Button } from "@/components/ui/button"; import { motion } from "framer-motion";

export default function ProAimHub() { const [screen, setScreen] = useState("home");

const renderHome = () => ( <div className="grid grid-cols-1 gap-4 p-4"> <motion.h1 initial={{ opacity: 0, y: -10 }} animate={{ opacity: 1, y: 0 }} className="text-2xl font-bold text-red-500 text-center" > ProAim Hub </motion.h1>

<Card className="bg-black text-white border-red-600">
    <CardContent className="p-4 space-y-3">
      <Button onClick={() => setScreen("train")}>🎯 Treinar Mira</Button>
      <Button onClick={() => setScreen("sensi")}>📊 Sensibilidade</Button>
      <Button onClick={() => setScreen("hud")}>🎮 HUD Setup</Button>
      <Button onClick={() => setScreen("perf")}>⚙️ Performance</Button>
    </CardContent>
  </Card>
</div>

);

const renderTrain = () => ( <div className="p-4 text-center space-y-4"> <h2 className="text-xl text-red-500">Treinador de Mira</h2> <p className="text-white">Clique no botão o mais rápido possível!</p>

<GameReaction />

  <Button onClick={() => setScreen("home")}>Voltar</Button>
</div>

);

const renderSensi = () => ( <div className="p-4 text-white space-y-2"> <h2 className="text-red-500 text-xl">Sensibilidade Recomendada</h2> <p>📱 Geral: 90 - 100</p> <p>🎯 Red Dot: 85 - 95</p> <p>🔭 2x: 75 - 85</p> <p>🔭 4x: 65 - 75</p> <Button onClick={() => setScreen("home")}>Voltar</Button> </div> );

const renderHud = () => ( <div className="p-4 text-white space-y-2"> <h2 className="text-red-500 text-xl">HUD Setup</h2> <p>Configure seu layout manualmente no jogo.</p> <p>Dica: mantenha botões próximos ao polegar.</p> <Button onClick={() => setScreen("home")}>Voltar</Button> </div> );

const renderPerf = () => ( <div className="p-4 text-white space-y-2"> <h2 className="text-red-500 text-xl">Performance</h2> <p>✔ Feche apps em segundo plano</p> <p>✔ Use modo desempenho do celular</p> <p>✔ Reduza gráficos do jogo</p> <Button onClick={() => setScreen("home")}>Voltar</Button> </div> );

return ( <div className="min-h-screen bg-black"> {screen === "home" && renderHome()} {screen === "train" && renderTrain()} {screen === "sensi" && renderSensi()} {screen === "hud" && renderHud()} {screen === "perf" && renderPerf()} </div> ); }

function GameReaction() { const [time, setTime] = useState(null); const [start, setStart] = useState(false);

const handleStart = () => { setStart(true); setTime(null);

const delay = Math.random() * 3000 + 1000;

setTimeout(() => {
  const startTime = Date.now();
  setTime(startTime);
}, delay);

};

const handleClick = () => { if (!time) return; const reaction = Date.now() - time; alert(Seu tempo de reação: ${reaction}ms); setStart(false); setTime(null); };

return ( <div className="space-y-3"> {!start ? ( <Button onClick={handleStart}>Iniciar Teste</Button> ) : ( <Button onClick={handleClick} className="bg-red-600"> Clicar Agora! </Button> )} </div> ); }

https://github.com/user-attachments/assets/ba075767-4d6c-43bd-8b0b-d4d9a73f8acf

<img width="1080" height="2400" alt="1000001272" src="https://github.com/user-attachments/assets/c35b7b58-1c52-4579-8c41-b56c1b1b5706" />
