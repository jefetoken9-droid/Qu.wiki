`import React, { useState, useEffect, useRef } from 'react';
import { 
  Terminal, Wallet, Cpu, Shield, Zap, Database, Settings, 
  Send, TrendingUp, Lock, Eye, EyeOff, Code, ChevronRight, 
  CheckCircle2, RefreshCw, Layers, ExternalLink, Activity,
  Server, HardDrive, BarChart3, Globe, Play, FileCode, Microchip,
  ArrowUpCircle, ArrowDownCircle, Cloud
} from 'lucide-react';

// Constantes de configuración con credenciales y pool de DIAMANTE
const API_CONFIG = {
  gemini: "AIzaSyCI_8w5sRDXC3pGcGDx1mwMvCDfMDWjjyE",
  solanaWallet: "DNtKVnhBub6ikXE782PK64ZUv8GgaAWQyVTgDrEvxUDV",
  mexcAccess: "mx0vglmLLtyoQbuL32",
  mexcSecret: "2eeb25e9f22b46bb932a4f0a88510f11",
  linkedIP: "159.138.132.216",
  diamantePool: "8oiVbfQT4ErS1wciaTuJhCSn1EuPn37wThA5MypiBq6K"
};

const App = () => {
  const [activeTab, setActiveTab] = useState('terminal');
  const [messages, setMessages] = useState([
    { role: 'system', content: 'DEEP GOLD OS v4.8. NVIDIA Core + Solana Mainnet Integrated.' }
  ]);
  const [input, setInput] = useState('');
  const [isGenerating, setIsGenerating] = useState(false);
  const [showKeys, setShowKeys] = useState(false);
  const [diamantePrice, setDiamantePrice] = useState(0.000421);
  const [logs, setLogs] = useState([
    "[OK] solana-cli ping success - 12ms",
    "[INFO] Initializing NVIDIA Megatron-LM context..."
  ]);

  const scrollRef = useRef(null);

  useEffect(() => {
    if (scrollRef.current) scrollRef.current.scrollTop = scrollRef.current.scrollHeight;
  }, [messages, isGenerating]);

  useEffect(() => {
    const interval = setInterval(() => {
      setDiamantePrice(prev => prev * (1 + (Math.random() * 0.003 - 0.0015)));
    }, 2500);
    return () => clearInterval(interval);
  }, []);

  const addLog = (msg) => {
    setLogs(prev => [`[${new Date().toLocaleTimeString()}] ${msg}`, ...prev.slice(0, 10)]);
  };

  const handleAction = (action) => {
    addLog(`Executing: ${action.toUpperCase()}...`);
    // Simulación de interacción con el backend
    setTimeout(() => {
      addLog(`Success: ${action.toUpperCase()} transaction confirmed on Solana.`);
    }, 800);
  };

  const callGemini = async (prompt) => {
    const url = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${API_CONFIG.gemini}`;
    const response = await fetch(url, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        contents: [{ parts: [{ text: prompt }] }],
        systemInstruction: { 
          parts: [{ text: `Eres Deep Gold OS. Eres un experto en Solana Mainnet y NVIDIA Megatron-LM. Ayudas al usuario a desplegar modelos GPT y gestionar el token DIAMANTE (Pool: ${API_CONFIG.diamantePool}).` }] 
        }
      })
    });
    const data = await response.json();
    return data.candidates?.[0]?.content?.parts?.[0]?.text;
  };

  const handleTerminalSubmit = async (e) => {
    e.preventDefault();
    if (!input.trim() || isGenerating) return;
    const userMsg = { role: 'user', content: input };
    setMessages(prev => [...prev, userMsg]);
    setInput('');
    setIsGenerating(true);
    try {
      const result = await callGemini(input);
      setMessages(prev => [...prev, { role: 'ai', content: result }]);
    } catch (err) {
      setMessages(prev => [...prev, { role: 'system', content: `CRITICAL_ERROR: ${err.message}` }]);
    } finally {
      setIsGenerating(false);
    }
  };

  return (
    <div className="flex h-screen bg-[#010101] text-gray-200 font-mono overflow-hidden">
      {/* Sidebar Principal */}
      <aside className="w-64 border-r border-white/5 bg-[#030303] flex flex-col">
        <div className="p-6 border-b border-white/5">
          <div className="flex items-center gap-3">
            <div className="p-2 bg-yellow-500 rounded shadow-[0_0_25px_rgba(234,179,8,0.25)]">
              <Zap className="text-black" size={18} fill="black" />
            </div>
            <h1 className="text-sm font-black tracking-[0.2em] text-white uppercase italic">Deep Gold</h1>
          </div>
          <div className="mt-4 flex items-center gap-2">
            <div className="w-2 h-2 rounded-full bg-blue-500 animate-pulse" />
            <span className="text-[10px] text-gray-500 font-bold uppercase">NVIDIA-SOL CORE</span>
          </div>
        </div>

        <nav className="flex-1 p-3 space-y-1">
          {[
            { id: 'terminal', icon: Terminal, label: 'Neural Core' },
            { id: 'notebook', icon: FileCode, label: 'Jupyter Hub' },
            { id: 'mexc', icon: BarChart3, label: 'MEXC Exchange' },
            { id: 'megatron', icon: Cpu, label: 'Megatron-LM' },
            { id: 'vault', icon: Lock, label: 'Security Vault' }
          ].map(item => (
            <button
              key={item.id}
              onClick={() => setActiveTab(item.id)}
              className={`w-full flex items-center gap-3 px-4 py-3 rounded-lg transition-all ${
                activeTab === item.id 
                ? 'bg-yellow-500/10 text-yellow-500 border border-yellow-500/20 shadow-[0_0_15px_rgba(234,179,8,0.1)]' 
                : 'text-gray-500 hover:text-gray-200 hover:bg-white/5'
              }`}
            >
              <item.icon size={16} />
              <span className="text-[11px] font-bold uppercase tracking-wider">{item.label}</span>
            </button>
          ))}
        </nav>

        <div className="p-4 border-t border-white/5 flex flex-col gap-2">
           <div className="flex justify-between items-center text-[9px] text-gray-600">
              <span>NVIDIA_RANK: 0</span>
              <span className="text-green-600">MASTER</span>
           </div>
           <div className="text-[8px] text-gray-700 font-black uppercase">Copyright (c) 2025, NVIDIA</div>
        </div>
      </aside>

      {/* Main Container */}
      <main className="flex-1 flex flex-col relative">
        <header className="h-16 border-b border-white/5 bg-[#030303]/90 backdrop-blur-md flex items-center justify-between px-8 z-10">
          <div className="flex items-center gap-8">
             <div className="flex items-center gap-2">
               <Activity size={14} className="text-blue-500" />
               <span className="text-[10px] font-black text-gray-400 uppercase">Pool: DIAMANTE</span>
             </div>
             <div className="h-4 w-px bg-white/10" />
             <div className="flex items-center gap-2">
               <Database size={14} className="text-orange-500" />
               <span className="text-[10px] font-black text-gray-400 uppercase">SOL-RPC: Confirmed</span>
             </div>
          </div>
          <div className="flex gap-4">
             <div className="bg-yellow-500/10 border border-yellow-500/20 px-4 py-1.5 rounded-full flex items-center gap-2">
               <span className="text-[10px] text-yellow-500 font-black">DIAMANTE</span>
               <span className="text-white text-xs font-mono">${diamantePrice.toFixed(6)}</span>
             </div>
          </div>
        </header>

        <div className="flex-1 overflow-hidden p-6 bg-[#010101]">
          {activeTab === 'terminal' && (
            <div className="h-full flex flex-col max-w-5xl mx-auto">
              <div ref={scrollRef} className="flex-1 overflow-y-auto space-y-3 mb-4 scrollbar-hide pr-2">
                {messages.map((msg, i) => (
                  <div key={i} className={`flex ${msg.role === 'user' ? 'justify-end' : 'justify-start'}`}>
                    <div className={`p-4 rounded-2xl max-w-[90%] text-sm ${
                      msg.role === 'user' 
                      ? 'bg-yellow-500 text-black font-bold shadow-lg' 
                      : 'bg-[#080808] border border-white/5 text-gray-300 font-mono leading-relaxed shadow-xl'
                    }`}>
                      {msg.content}
                    </div>
                  </div>
                ))}
                {isGenerating && (
                  <div className="flex gap-2 p-4 bg-white/5 w-fit rounded-full animate-pulse">
                    <div className="w-1.5 h-1.5 bg-yellow-500 rounded-full" />
                    <div className="w-1.5 h-1.5 bg-yellow-500 rounded-full" />
                    <div className="w-1.5 h-1.5 bg-yellow-500 rounded-full" />
                  </div>
                )}
              </div>
              <div className="relative group">
                <ChevronRight className="absolute left-4 top-1/2 -translate-y-1/2 text-yellow-500" size={18} />
                <input 
                  value={input}
                  onChange={(e) => setInput(e.target.value)}
                  onKeyDown={(e) => e.key === 'Enter' && handleTerminalSubmit(e)}
                  placeholder="Comandos NVIDIA / Solana CLI..."
                  className="w-full bg-[#080808] border border-white/5 rounded-2xl py-5 pl-12 pr-6 focus:outline-none focus:border-yellow-500/40 text-xs text-white"
                />
              </div>
            </div>
          )}

          {activeTab === 'notebook' && (
            <div className="max-w-6xl mx-auto h-full flex flex-col space-y-4">
              <div className="flex items-center justify-between">
                <h2 className="text-sm font-black uppercase text-gray-400">Jupyter Hub: Megatron-Solana Integration</h2>
                <button 
                  onClick={() => handleAction('deploy_notebook')}
                  className="flex items-center gap-2 bg-green-600/20 text-green-500 border border-green-600/30 px-3 py-1.5 rounded-lg text-[10px] font-bold hover:bg-green-600/30 transition-all"
                >
                  <Play size={12} /> DEPLOY ALL SCRIPTS
                </button>
              </div>
              
              <div className="flex-1 space-y-4 overflow-y-auto scrollbar-hide">
                <div className="bg-[#080808] border border-white/5 rounded-xl overflow-hidden shadow-xl">
                  <div className="bg-white/5 px-4 py-2 text-[10px] text-gray-500 font-bold border-b border-white/5">
                    # CELL [1]: Copyright (c) 2025, NVIDIA CORPORATION. All rights reserved.
                  </div>
                  <pre className="p-5 font-mono text-[10px] text-blue-400 overflow-x-auto leading-relaxed">
{`import os
import torch
from solana.rpc.async_api import AsyncClient
from megatron.core import parallel_state
from megatron.core.models.gpt.gpt_model import GPTModel

# Configuración de Solana Mainnet
SOLANA_RPC_URL = "https://api.mainnet-beta.solana.com"

async def initialize_megatron_solana():
    # Inicialización de estado paralelo de NVIDIA
    parallel_state.initialize_model_parallel(1, 1)
    
    # Cliente Async para Solana
    client = AsyncClient(SOLANA_RPC_URL)
    print("Megatron-LM & Solana RPC Initialized")

# Ejecutar proceso
asyncio.run(initialize_megatron_solana())`}
                  </pre>
                </div>

                <div className="bg-[#080808] border border-white/5 rounded-xl overflow-hidden shadow-xl">
                  <div className="bg-white/5 px-4 py-2 text-[10px] text-gray-500 font-bold border-b border-white/5 flex justify-between">
                    <span>CELL [2]: SolanaModelManager (Checkpoint Storage)</span>
                  </div>
                  <pre className="p-5 font-mono text-[10px] text-yellow-500/80 overflow-x-auto leading-relaxed">
{`class SolanaModelManager:
    """Manager para interactuar con modelos en Solana Mainnet"""
    def __init__(self, rpc_url: str = SOLANA_RPC_URL):
        self.client = AsyncClient(rpc_url)
        self.keypair = self._load_keypair()
    
    async def upload_model_metadata(self, model_hash: str, model_config: dict):
        # Sube metadata del modelo NVIDIA a Solana Blockchain
        transaction = Transaction()
        # [Lógica de Anchor program]
        result = await self.client.send_transaction(transaction, self.keypair)
        return result`}
                  </pre>
                </div>
              </div>
            </div>
          )}

          {activeTab === 'mexc' && (
            <div className="max-w-6xl mx-auto space-y-6">
              <div className="grid grid-cols-1 lg:grid-cols-2 gap-6">
                <div className="bg-[#080808] border border-white/5 rounded-2xl p-6 shadow-2xl">
                  <div className="flex items-center justify-between mb-6">
                    <h3 className="font-bold text-xs uppercase text-yellow-500">Trading Terminal</h3>
                    <TrendingUp size={16} className="text-gray-600" />
                  </div>
                  <div className="space-y-4">
                    <div className="bg-black p-4 rounded-xl border border-white/10 flex justify-between items-center">
                       <div>
                         <div className="text-[9px] text-gray-600 uppercase">Pair</div>
                         <div className="text-xs font-bold text-white uppercase">DIAMANTE/USDT</div>
                       </div>
                       <div className="text-right">
                         <div className="text-[9px] text-gray-600 uppercase">Last Price</div>
                         <div className="text-xs font-bold text-yellow-500">${diamantePrice.toFixed(6)}</div>
                       </div>
                    </div>
                    <div className="flex gap-3 pt-2">
                       <button 
                        onClick={() => handleAction('buy')}
                        className="flex-1 bg-green-600 text-white font-black py-4 rounded-xl text-xs uppercase hover:bg-green-500 transition-all flex items-center justify-center gap-2"
                       >
                         <ArrowUpCircle size={16} /> Buy (Long)
                       </button>
                       <button 
                        onClick={() => handleAction('sell')}
                        className="flex-1 bg-red-600 text-white font-black py-4 rounded-xl text-xs uppercase hover:bg-red-500 transition-all flex items-center justify-center gap-2"
                       >
                         <ArrowDownCircle size={16} /> Sell (Short)
                       </button>
                    </div>
                  </div>
                </div>

                <div className="bg-[#080808] border border-white/5 rounded-2xl p-6 flex flex-col">
                   <h3 className="font-bold text-xs mb-4 uppercase text-blue-400">Deep Gold Log Stream</h3>
                   <div className="flex-1 space-y-2 font-mono text-[9px] text-gray-500 overflow-y-auto scrollbar-hide">
                      {logs.map((log, i) => (
                        <div key={i} className={log.includes('OK') || log.includes('Success') ? 'text-green-500/80' : ''}>
                          {log}
                        </div>
                      ))}
                   </div>
                </div>
              </div>
            </div>
          )}

          {activeTab === 'megatron' && (
            <div className="max-w-6xl mx-auto space-y-6">
               <div className="bg-[#080808] border border-white/5 rounded-2xl p-8 relative overflow-hidden shadow-2xl border-l-4 border-l-purple-500">
                  <div className="absolute top-0 right-0 p-8 opacity-5">
                    <Microchip size={140} />
                  </div>
                  <div className="flex items-center gap-3 mb-6">
                    <Cpu size={24} className="text-purple-500" />
                    <h3 className="font-bold text-sm text-white uppercase italic tracking-widest">
                      NVIDIA Megatron-LM CORE ENGINE
                    </h3>
                  </div>
                  <div className="grid grid-cols-1 md:grid-cols-2 gap-8 z-10 relative">
                     <div className="space-y-4">
                        <div className="bg-black/50 p-6 rounded-xl border border-white/10 shadow-inner">
                           <div className="text-[10px] text-purple-500 font-bold mb-3 uppercase tracking-widest">Parallelism Config</div>
                           <div className="space-y-2 text-[10px] text-gray-400 font-mono">
                              <div>TENSOR_PARALLEL_SIZE: 1</div>
                              <div>PIPELINE_PARALLEL_SIZE: 1</div>
                              <div>PRECISION: BF16_MIXED</div>
                           </div>
                           <button 
                             onClick={() => handleAction('recompile_shards')}
                             className="mt-4 w-full py-2 bg-purple-600/20 text-purple-400 border border-purple-500/30 rounded-lg text-[9px] font-bold hover:bg-purple-600/30"
                           >
                             RECOMPILE SHARDS
                           </button>
                        </div>
                     </div>
                     <div className="space-y-4">
                        <div className="bg-black/50 p-6 rounded-xl border border-white/10 shadow-inner">
                           <div className="text-[10px] text-blue-500 font-bold mb-3 uppercase tracking-widest">On-Chain Deployment</div>
                           <div className="space-y-2 text-[10px] text-gray-400 font-mono">
                              <div>MODEL_ID: GPT_D_GOLD_4.5</div>
                              <div>SOLANA_PROG: YourModelStore...</div>
                              <div>STATUS: READY_FOR_SYNC</div>
                           </div>
                           <button 
                             onClick={() => handleAction('sync_checkpoint')}
                             className="mt-4 w-full py-2 bg-blue-600/20 text-blue-400 border border-blue-500/30 rounded-lg text-[9px] font-bold hover:bg-blue-600/30 flex items-center justify-center gap-2"
                           >
                             <Cloud size={12} /> SYNC CHECKPOINT
                           </button>
                        </div>
                     </div>
                  </div>
               </div>
            </div>
          )}

          {activeTab === 'vault' && (
            <div className="max-w-2xl mx-auto bg-[#080808] border border-white/5 rounded-2xl p-8 shadow-2xl relative overflow-hidden">
              <div className="absolute top-0 right-0 p-4 opacity-5">
                <Shield size={100} />
              </div>
              <div className="flex items-center justify-between mb-8 relative z-10">
                <div>
                  <h2 className="text-sm font-black uppercase tracking-[0.2em] text-white">Security Keysets</h2>
                  <p className="text-[9px] text-gray-600 mt-1 uppercase">Authoritative IP: {API_CONFIG.linkedIP}</p>
                </div>
                <button onClick={() => setShowKeys(!showKeys)} className="p-3 bg-white/5 rounded-xl hover:bg-white/10 transition-all border border-white/5">
                  {showKeys ? <EyeOff size={18} /> : <Eye size={18} />}
                </button>
              </div>
              <div className="space-y-5 relative z-10">
                {[
                  { label: 'MEXC Secret', value: API_CONFIG.mexcSecret },
                  { label: 'Solana CLI Owner', value: API_CONFIG.solanaWallet },
                  { label: 'Neural Core API', value: API_CONFIG.gemini }
                ].map((api, i) => (
                  <div key={i} className="space-y-1">
                    <label className="text-[9px] font-black uppercase text-gray-600">{api.label}</label>
                    <div className="bg-black p-4 rounded-xl border border-white/5 flex justify-between items-center group">
                      <code className="text-[10px] text-yellow-500/80 break-all font-mono">
                        {showKeys ? api.value : "••••••••••••••••••••••••••••••••••••••••••••••••"}
                      </code>
                      <button className="text-gray-700 hover:text-white transition-colors opacity-0 group-hover:opacity-100">
                        <ExternalLink size={12} />
             `
