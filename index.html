import React, { useState, useEffect, useMemo } from 'react';
import { ScatterChart, Scatter, XAxis, YAxis, CartesianGrid, Tooltip, ResponsiveContainer, ZAxis, ReferenceLine, Cell } from 'recharts';
import { Heart, Users, PlusCircle, Trash2, Info, LayoutDashboard, QrCode, Save, X, Copy, Check, Edit2, Globe, Settings } from 'lucide-react';
import { initializeApp } from 'firebase/app';
import { getAnalytics } from 'firebase/analytics';
import { getAuth, signInAnonymously, onAuthStateChanged } from 'firebase/auth';
import { getFirestore, collection, doc, setDoc, onSnapshot, query, addDoc, serverTimestamp, deleteDoc } from 'firebase/firestore';

// --- Firebase 初始化 (已整合 sel-checkin 正式環境設定) ---
const firebaseConfig = {
  apiKey: "AIzaSyAl4jHceVrg4fpK0QVqlS73dwFmZxi2Xuw",
  authDomain: "sel-checkin.firebaseapp.com",
  projectId: "sel-checkin",
  storageBucket: "sel-checkin.firebasestorage.app",
  messagingSenderId: "174684487278",
  appId: "1:174684487278:web:3dc172772bf88c8594307f",
  measurementId: "G-02B73F8YQP"
};

const app = initializeApp(firebaseConfig);
const analytics = getAnalytics(app);
const auth = getAuth(app);
const db = getFirestore(app);
const appId = 'sel-checkin-prod';

// --- 情緒詞庫 (根據 Mood Meter) ---
const MOOD_VOCABULARY = {
  red: [
    { name: '勃然大怒', en: 'Enraged', x: -5, y: 5 },
    { name: '驚慌失措', en: 'Panicked', x: -4, y: 5 },
    { name: '壓力大', en: 'Stressful', x: -3, y: 4 },
    { name: '焦慮', en: 'Anxious', x: -2, y: 3 },
    { name: '被惹惱', en: 'Annoyed', x: -1, y: 1 },
    { name: '氣沖沖', en: 'Furious', x: -4, y: 4 },
    { name: '沮喪', en: 'Frustrated', x: -3, y: 3 },
    { name: '神經緊繃', en: 'Tense', x: -2, y: 2 },
  ],
  yellow: [
    { name: '欣喜若狂', en: 'Ecstatic', x: 5, y: 5 },
    { name: '振奮', en: 'Upbeat', x: 4, y: 4 },
    { name: '驚喜', en: 'Surprised', x: 3, y: 5 },
    { name: '愉快', en: 'Cheerful', x: 2, y: 3 },
    { name: '充滿動力', en: 'Motivated', x: 3, y: 3 },
    { name: '開心', en: 'Happy', x: 4, y: 2 },
    { name: '樂觀', en: 'Optimistic', x: 5, y: 1 },
    { name: '充滿啟發', en: 'Inspired', x: 2, y: 4 },
  ],
  blue: [
    { name: '絕望', en: 'Hopeless', x: -5, y: -5 },
    { name: '抑鬱', en: 'Depressed', x: -4, y: -4 },
    { name: '孤單', en: 'Lonely', x: -3, y: -3 },
    { name: '難過', en: 'Sad', x: -2, y: -2 },
    { name: '失望', en: 'Disappointed', x: -3, y: -1 },
    { name: '無聊', en: 'Bored', x: -1, y: -1 },
    { name: '疲累', en: 'Tired', x: -1, y: -2 },
    { name: '精疲力竭', en: 'Exhausted', x: -4, y: -5 },
  ],
  green: [
    { name: '安詳', en: 'Serene', x: 5, y: -5 },
    { name: '平靜', en: 'Calm', x: 4, y: -4 },
    { name: '放鬆', en: 'Relaxed', x: 3, y: -3 },
    { name: '滿意', en: 'Satisfied', x: 2, y: -2 },
    { name: '舒適', en: 'Cozy', x: 4, y: -2 },
    { name: '安全感', en: 'Secure', x: 3, y: -1 },
    { name: '隨和', en: 'Easygoing', x: 1, y: -1 },
    { name: '沉思', en: 'Thoughtful', x: 1, y: -3 },
  ]
};

const App = () => {
  const [user, setUser] = useState(null);
  const [activeTab, setActiveTab] = useState('checkin');
  const [history, setHistory] = useState([]);
  const [currentSelection, setCurrentSelection] = useState({ x: 0, y: 0 });
  const [selectedWord, setSelectedWord] = useState(null);
  const [note, setNote] = useState('');
  const [showQR, setShowQR] = useState(false);
  const [isLoading, setIsLoading] = useState(true);

  // 房間與網址設定
  const [roomId, setRoomId] = useState('DEFAULT_ROOM');
  const [isEditingRoom, setIsEditingRoom] = useState(false);
  const [publicUrl, setPublicUrl] = useState(window.location.href);
  const [isEditingUrl, setIsEditingUrl] = useState(false);
  const [copied, setCopied] = useState(false);

  // 1. 處理身份驗證
  useEffect(() => {
    const initAuth = async () => {
      try {
        await signInAnonymously(auth);
      } catch (err) {
        console.error("Auth initialization failed:", err);
      }
    };
    initAuth();
    const unsubscribe = onAuthStateChanged(auth, (u) => {
      setUser(u);
      setIsLoading(false);
    });
    return () => unsubscribe();
  }, []);

  // 2. 訂閱 Firestore 數據
  useEffect(() => {
    // 必須先驗證身份才執行查詢
    if (!user) return;
    
    // 使用正確的路徑結構：/artifacts/{appId}/public/data/{roomId}
    const moodCollection = collection(db, 'artifacts', appId, 'public', 'data', roomId);
    
    // 監聽數據變動
    const unsubscribe = onSnapshot(moodCollection, (snapshot) => {
      const data = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
      // 在前端進行排序
      const sorted = data.sort((a, b) => {
        const timeA = a.timestamp?.toMillis ? a.timestamp.toMillis() : 0;
        const timeB = b.timestamp?.toMillis ? b.timestamp.toMillis() : 0;
        return timeB - timeA;
      });
      setHistory(sorted);
    }, (err) => {
      console.error("Firestore Permission or Query Error:", err);
    });

    return () => unsubscribe();
  }, [user, roomId]);

  const getQuadrantColor = (x, y) => {
    if (x >= 0 && y >= 0) return '#FDE047'; // 黃
    if (x < 0 && y >= 0) return '#F87171'; // 紅
    if (x < 0 && y < 0) return '#60A5FA';  // 藍
    return '#4ADE80'; // 綠
  };

  const saveToCloud = async () => {
    if (!selectedWord || !user) return;
    try {
      const moodCollection = collection(db, 'artifacts', appId, 'public', 'data', roomId);
      await addDoc(moodCollection, {
        userId: user.uid,
        word: selectedWord.name,
        x: currentSelection.x,
        y: currentSelection.y,
        note: note,
        color: getQuadrantColor(currentSelection.x, currentSelection.y),
        timestamp: serverTimestamp()
      });
      setSelectedWord(null);
      setNote('');
      setActiveTab('dashboard');
    } catch (err) {
      console.error("Error saving mood data:", err);
    }
  };

  const handleCopyLink = () => {
    const textArea = document.createElement("textarea");
    textArea.value = publicUrl;
    document.body.appendChild(textArea);
    textArea.select();
    document.execCommand('copy');
    setCopied(true);
    setTimeout(() => setCopied(false), 2000);
    document.body.removeChild(textArea);
  };

  const suggestedWords = useMemo(() => {
    const quad = currentSelection.x >= 0 
      ? (currentSelection.y >= 0 ? 'yellow' : 'green')
      : (currentSelection.y >= 0 ? 'red' : 'blue');
    return MOOD_VOCABULARY[quad];
  }, [currentSelection]);

  const topMood = useMemo(() => {
    if (history.length === 0) return "尚無資料";
    const counts = history.reduce((acc, curr) => {
      acc[curr.word] = (acc[curr.word] || 0) + 1;
      return acc;
    }, {});
    return Object.entries(counts).sort((a, b) => b[1] - a[1])[0][0];
  }, [history]);

  if (isLoading) return (
    <div className="min-h-screen flex items-center justify-center bg-slate-50 font-sans">
      <div className="flex flex-col items-center gap-4">
        <div className="w-8 h-8 border-4 border-indigo-600 border-t-transparent rounded-full animate-spin"></div>
        <p className="text-slate-500 font-medium">連線中，請稍候...</p>
      </div>
    </div>
  );

  return (
    <div className="min-h-screen bg-slate-50 text-slate-900 font-sans pb-12">
      {/* 導覽列 */}
      <header className="bg-white border-b px-6 py-4 sticky top-0 z-50 flex justify-between items-center shadow-sm">
        <div className="flex items-center gap-3">
          <div className="bg-indigo-600 p-2 rounded-lg">
            <Heart className="text-white w-5 h-5" />
          </div>
          <div>
            <div className="flex items-center gap-2">
              <h1 className="text-lg font-bold text-slate-800 leading-none">SEL 即時情緒看板</h1>
              <span className="bg-indigo-100 text-indigo-700 text-[10px] px-2 py-0.5 rounded-full font-bold">房間: {roomId}</span>
            </div>
          </div>
        </div>
        <nav className="flex gap-2">
          <button onClick={() => setActiveTab('checkin')} className={`px-4 py-2 rounded-full text-sm font-medium transition-all ${activeTab === 'checkin' ? 'bg-indigo-600 text-white shadow-md' : 'text-slate-500 hover:bg-slate-100'}`}>我要打卡</button>
          <button onClick={() => setActiveTab('dashboard')} className={`px-4 py-2 rounded-full text-sm font-medium transition-all ${activeTab === 'dashboard' ? 'bg-indigo-600 text-white shadow-md' : 'text-slate-500 hover:bg-slate-100'}`}>即時看板</button>
        </nav>
      </header>

      <main className="max-w-6xl mx-auto p-4 md:p-8">
        {/* 房間設定 (僅限打卡頁面) */}
        {activeTab === 'checkin' && (
          <div className="mb-6 flex justify-end">
            <div className="bg-white p-2 rounded-xl border flex items-center gap-2 shadow-sm">
              <Settings className="w-4 h-4 text-slate-400 ml-2" />
              {isEditingRoom ? (
                <div className="flex items-center gap-1">
                  <input 
                    className="border-none bg-slate-50 px-2 py-1 text-sm rounded focus:ring-1 focus:ring-indigo-500 w-32"
                    value={roomId} 
                    onChange={e => setRoomId(e.target.value.toUpperCase().replace(/\s/g, ''))}
                    placeholder="輸入房間代碼"
                  />
                  <button onClick={() => setIsEditingRoom(false)} className="bg-green-600 text-white p-1 rounded hover:bg-green-700"><Check className="w-4 h-4" /></button>
                </div>
              ) : (
                <div className="flex items-center gap-2 pr-2">
                  <span className="text-sm font-medium text-slate-600">活動房間：<span className="font-bold text-indigo-600">{roomId}</span></span>
                  <button onClick={() => setIsEditingRoom(true)} className="text-slate-400 hover:text-indigo-600 transition-colors"><Edit2 className="w-3 h-3" /></button>
                </div>
              )}
            </div>
          </div>
        )}

        {activeTab === 'checkin' ? (
          <div className="grid lg:grid-cols-2 gap-10 animate-in fade-in duration-500">
            {/* 情緒網格 */}
            <div className="bg-white p-6 rounded-3xl shadow-sm border border-slate-100">
               <div className="mb-6">
                  <h2 className="text-xl font-bold text-slate-800">今天你感覺如何？</h2>
                  <p className="text-sm text-slate-500">請在對應能量與愉悅度的網格位置點擊</p>
                </div>
                <div className="relative aspect-square w-full grid grid-cols-10 grid-rows-10 border-2 border-slate-200 overflow-hidden rounded-2xl cursor-crosshair shadow-inner">
                  <div className="absolute inset-0 grid grid-cols-2 grid-rows-2 opacity-50 pointer-events-none">
                    <div className="bg-red-400 border-r-2 border-b-2 border-white"></div>
                    <div className="bg-yellow-400 border-l-2 border-b-2 border-white"></div>
                    <div className="bg-blue-400 border-r-2 border-t-2 border-white"></div>
                    <div className="bg-green-400 border-l-2 border-t-2 border-white"></div>
                  </div>
                  {Array.from({ length: 100 }).map((_, i) => {
                    const row = Math.floor(i / 10);
                    const col = i % 10;
                    const x = col - 5;
                    const y = 4 - row;
                    const isSelected = currentSelection.x === x && currentSelection.y === y;
                    return (
                      <div key={i} onClick={() => { setCurrentSelection({ x, y }); setSelectedWord(null); }} className={`z-10 border-[0.5px] border-white/10 hover:bg-white/40 transition-colors flex items-center justify-center ${isSelected ? 'ring-4 ring-indigo-600 ring-inset bg-white/60' : ''}`}>
                        {isSelected && <div className="w-3 h-3 bg-indigo-600 rounded-full shadow-lg animate-pulse"></div>}
                      </div>
                    );
                  })}
                </div>
                <div className="flex justify-between mt-4 text-[10px] font-black text-slate-400 uppercase">
                  <span>← 不悅 (Unpleasant)</span>
                  <span>愉快 (Pleasant) →</span>
                </div>
            </div>

            {/* 情緒標記與送出 */}
            <div className="bg-white p-8 rounded-3xl shadow-sm border border-slate-100 space-y-6">
                <h3 className="text-sm font-bold text-slate-500 uppercase tracking-widest">請選擇情緒詞彙</h3>
                <div className="grid grid-cols-2 gap-3">
                  {suggestedWords.map(word => (
                    <button key={word.name} onClick={() => setSelectedWord(word)} className={`p-4 rounded-2xl border-2 text-left transition-all ${selectedWord?.name === word.name ? 'border-indigo-600 bg-indigo-50 shadow-md transform scale-[1.02]' : 'border-slate-50 bg-slate-50/50 hover:bg-white'}`}>
                      <div className="font-bold text-slate-800">{word.name}</div>
                      <div className="text-[10px] text-slate-400 uppercase">{word.en}</div>
                    </button>
                  ))}
                </div>
                <textarea 
                  value={note} 
                  onChange={e => setNote(e.target.value)} 
                  placeholder="簡單寫下為什麼有這種感覺？" 
                  className="w-full p-4 rounded-2xl bg-slate-50 border-none focus:ring-2 focus:ring-indigo-500 min-h-[120px] text-sm shadow-inner" 
                />
                <button 
                  disabled={!selectedWord} 
                  onClick={saveToCloud} 
                  className={`w-full py-4 rounded-2xl font-bold text-lg shadow-xl transition-all ${selectedWord ? 'bg-indigo-600 text-white hover:bg-indigo-700 transform hover:-translate-y-1 active:scale-95' : 'bg-slate-200 text-slate-400 cursor-not-allowed'}`}
                >
                  確認並送出打卡
                </button>
            </div>
          </div>
        ) : (
          /* 即時看板模式 */
          <div className="space-y-8 animate-in fade-in slide-in-from-bottom-4 duration-700">
            <div className="flex flex-col lg:flex-row gap-6 items-stretch">
              <div className="flex-1 bg-white p-8 rounded-3xl shadow-lg border border-slate-100 relative overflow-hidden">
                <div className="flex justify-between items-center mb-8">
                  <div>
                    <h2 className="text-2xl font-black text-slate-800">全班情緒氣象圖</h2>
                    <p className="text-slate-500">當前房間: <span className="font-bold text-indigo-600">{roomId}</span> (收到 {history.length} 位回饋)</p>
                  </div>
                  <button onClick={() => setShowQR(true)} className="bg-slate-900 text-white px-5 py-3 rounded-2xl hover:bg-slate-800 flex items-center gap-2 shadow-lg transition-transform active:scale-95"><QrCode className="w-5 h-5" /> 分享 QR Code</button>
                </div>

                <div className="h-[500px] w-full relative">
                  <div className="absolute inset-0 grid grid-cols-2 grid-rows-2 opacity-10 pointer-events-none">
                    <div className="bg-red-500 border-r border-b"></div><div className="bg-yellow-500 border-l border-b"></div>
                    <div className="bg-blue-500 border-r border-t"></div><div className="bg-green-500 border-l border-t"></div>
                  </div>
                  <ResponsiveContainer width="100%" height="100%">
                    <ScatterChart margin={{ top: 20, right: 20, bottom: 20, left: 20 }}>
                      <CartesianGrid strokeDasharray="3 3" opacity={0.1} />
                      <XAxis type="number" dataKey="x" domain={[-5.5, 5.5]} hide />
                      <YAxis type="number" dataKey="y" domain={[-5.5, 5.5]} hide />
                      <ZAxis type="number" range={[300, 1200]} />
                      <ReferenceLine x={0} stroke="#cbd5e1" strokeWidth={3} />
                      <ReferenceLine y={0} stroke="#cbd5e1" strokeWidth={3} />
                      <Scatter data={history}>
                        {history.map((entry, index) => <Cell key={index} fill={entry.color} stroke="#fff" strokeWidth={2} className="drop-shadow-lg cursor-pointer" />)}
                      </Scatter>
                      <Tooltip cursor={{ strokeDasharray: '3 3' }} content={({ active, payload }) => {
                        if (active && payload?.[0]) {
                          const d = payload[0].payload;
                          return (
                            <div className="bg-white/95 backdrop-blur-sm p-3 rounded-xl shadow-2xl border border-slate-100">
                              <div className="font-black text-slate-800">{d.word}</div>
                              {d.note && <div className="text-xs text-slate-500 italic mt-1 border-l-2 border-indigo-200 pl-2">「{d.note}」</div>}
                            </div>
                          );
                        }
                        return null;
                      }} />
                    </ScatterChart>
                  </ResponsiveContainer>
                  
                  <div className="absolute top-4 left-1/2 -translate-x-1/2 font-black text-slate-300 tracking-widest text-[10px] uppercase">High Energy</div>
                  <div className="absolute bottom-4 left-1/2 -translate-x-1/2 font-black text-slate-300 tracking-widest text-[10px] uppercase">Low Energy</div>
                  <div className="absolute top-1/2 left-4 -translate-y-1/2 -rotate-90 font-black text-slate-300 tracking-widest text-[10px] uppercase">Unpleasant</div>
                  <div className="absolute top-1/2 right-4 -translate-y-1/2 rotate-90 font-black text-slate-300 tracking-widest text-[10px] uppercase">Pleasant</div>
                </div>
              </div>

              <div className="w-full lg:w-80 space-y-6">
                <div className="bg-indigo-600 text-white p-6 rounded-3xl shadow-xl">
                  <p className="text-xs opacity-80 font-bold tracking-widest uppercase mb-1">最普遍的心情</p>
                  <h3 className="text-4xl font-black">{topMood}</h3>
                  <div className="mt-4 flex items-center gap-2 bg-white/20 p-3 rounded-xl border border-white/10">
                    <Users className="w-5 h-5" />
                    <span className="text-sm font-medium">{history.length} 人參與中</span>
                  </div>
                </div>
                <div className="bg-white p-6 rounded-3xl shadow-sm border text-xs text-slate-600 space-y-4">
                  <h3 className="font-bold text-slate-800 text-sm flex items-center gap-2">
                    <Info className="w-4 h-4 text-indigo-500" />
                    狀態導覽
                  </h3>
                  <div className="space-y-3">
                    <div className="flex gap-2">
                      <div className="w-3 h-3 rounded-full bg-red-400 shrink-0 mt-0.5" />
                      <p><b>紅色多</b>：當前群體壓力較大，適合先進行放鬆練習。</p>
                    </div>
                    <div className="flex gap-2">
                      <div className="w-3 h-3 rounded-full bg-yellow-400 shrink-0 mt-0.5" />
                      <p><b>黃色多</b>：充滿活力，是非常棒的教學或互動時機。</p>
                    </div>
                    <div className="flex gap-2">
                      <div className="w-3 h-3 rounded-full bg-blue-400 shrink-0 mt-0.5" />
                      <p><b>藍色多</b>：大家感到疲憊或低落，適合給予適度休息。</p>
                    </div>
                    <div className="flex gap-2">
                      <div className="w-3 h-3 rounded-full bg-green-400 shrink-0 mt-0.5" />
                      <p><b>綠色多</b>：氛圍平和穩定，適合進行深度的專注學習。</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <div className="bg-white rounded-3xl shadow-sm border border-slate-100 overflow-hidden">
              <div className="p-6 bg-slate-50 border-b flex justify-between items-center">
                <h3 className="font-bold text-slate-800">最新打卡動態</h3>
                <span className="text-[10px] bg-green-100 text-green-700 px-2 py-1 rounded-full font-bold animate-pulse">LIVE UPDATING</span>
              </div>
              <div className="max-h-[400px] overflow-y-auto">
                <table className="w-full text-left">
                  <tbody className="divide-y divide-slate-50">
                    {history.map(item => (
                      <tr key={item.id} className="hover:bg-slate-50 transition-colors group">
                        <td className="px-6 py-4">
                          <div className="flex items-center gap-3">
                            <div className="w-10 h-10 rounded-xl flex items-center justify-center font-black text-white shadow-sm" style={{ backgroundColor: item.color }}>
                              {item.word[0]}
                            </div>
                            <div>
                              <div className="font-bold text-slate-800">{item.word}</div>
                              <div className="text-[10px] text-slate-400 uppercase">剛剛</div>
                            </div>
                          </div>
                        </td>
                        <td className="px-6 py-4">
                          <p className="text-sm text-slate-600 italic">
                            {item.note ? `「${item.note}」` : <span className="text-slate-300">無補充文字</span>}
                          </p>
                        </td>
                      </tr>
                    ))}
                    {history.length === 0 && (
                      <tr>
                        <td className="px-6 py-16 text-center text-slate-400 italic font-medium">尚無打卡記錄，請台下掃碼參與...</td>
                      </tr>
                    )}
                  </tbody>
                </table>
              </div>
            </div>
          </div>
        )}
      </main>

      {/* QR Code 彈窗 */}
      {showQR && (
        <div className="fixed inset-0 z-[100] flex items-center justify-center p-6 bg-slate-900/80 backdrop-blur-md animate-in fade-in duration-300">
          <div className="bg-white p-8 rounded-[40px] shadow-2xl max-w-md w-full text-center relative animate-in zoom-in-95 duration-300">
            <button onClick={() => setShowQR(false)} className="absolute top-6 right-6 p-2 rounded-full hover:bg-slate-100 transition-colors"><X className="w-6 h-6 text-slate-400" /></button>
            <h3 className="text-2xl font-black text-slate-800 mb-2">參與打卡活動</h3>
            <p className="text-slate-500 mb-6 text-sm px-4">請掃描下方 QR Code 進入。<br/><span className="text-amber-600 font-bold">請確保下方網址為部署後的公開網址！</span></p>
            
            <div className="bg-white p-4 rounded-3xl inline-block mb-6 border-4 border-slate-50 shadow-inner">
              <img 
                src={`https://api.qrserver.com/v1/create-qr-code/?size=300x300&ecc=M&data=${encodeURIComponent(publicUrl)}`} 
                alt="Participation QR Code" 
                className="w-56 h-56" 
              />
            </div>

            <div className="space-y-4 text-left">
              <div className="bg-slate-50 p-4 rounded-2xl border border-slate-200">
                <div className="flex justify-between items-center mb-2">
                  <span className="text-[10px] font-bold text-slate-400 uppercase flex items-center gap-1"><Globe className="w-3 h-3" /> 公開存取網址設定</span>
                  <button onClick={() => setIsEditingUrl(!isEditingUrl)} className="text-indigo-600 text-[10px] font-bold underline">手動更正</button>
                </div>
                {isEditingUrl ? (
                  <input className="w-full bg-white border border-indigo-200 rounded p-2 text-xs focus:ring-2 focus:ring-indigo-500 outline-none" value={publicUrl} onChange={e => setPublicUrl(e.target.value)} placeholder="貼上你的 Vercel/Netlify 網址" />
                ) : (
                  <div className="text-xs text-slate-500 truncate mb-2 select-all p-1 bg-white/50 rounded border border-dashed border-slate-200">{publicUrl}</div>
                )}
                <button onClick={handleCopyLink} className={`w-full py-2 rounded-xl text-xs font-bold transition-all ${copied ? 'bg-green-600 text-white' : 'bg-indigo-600 text-white hover:bg-indigo-700 active:scale-95'}`}>
                  {copied ? <span className="flex items-center justify-center gap-1"><Check className="w-3 h-3"/> 已複製到剪貼簿</span> : '複製分享連結'}
                </button>
              </div>
              <div className="bg-blue-50 p-4 rounded-2xl border border-blue-100 flex gap-3">
                <Info className="w-5 h-5 text-blue-500 flex-shrink-0" />
                <div className="text-[10px] text-blue-700 leading-relaxed">
                  <b>提示：</b><br/>
                  部署至 Firebase Hosting 後，系統會自動抓取您的公開網域（如 <code>sel-checkin.web.app</code>）。若需使用自訂網域，可點擊上方手動更正。
                </div>
              </div>
            </div>
          </div>
        </div>
      )}
    </div>
  );
};

export default App;
