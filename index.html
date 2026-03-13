import React, { useState, useEffect } from 'react';
import { 
  Search, 
  MapPin, 
  Save, 
  LogOut, 
  User as UserIcon, 
  Calendar, 
  BookOpen, 
  CheckCircle2,
  AlertCircle,
  RefreshCw,
  ArrowUp,
  X,
  Navigation2,
  Info,
  Clock,
  Layers,
  Edit2,
  Trash2,
  Check,
  Maximize2,
  Minimize2,
  ExternalLink,
  Map as MapIcon,
  Navigation
} from 'lucide-react';

const App = () => {
  // --- Configuration & Theme ---
  const COLORS = {
    primary: '#92C7CF',
    secondary: '#AAD7D9',
    bg: '#FBF9F1',
    accent: '#E5E1DA',
    white: '#FFFFFF'
  };

  // --- States ---
  const [isLoggedIn, setIsLoggedIn] = useState(false);
  const [user, setUser] = useState(null);
  const [loginForm, setLoginForm] = useState({ username: '', password: '' });
  const [sheetData, setSheetData] = useState([]); 
  const [history, setHistory] = useState([]);    
  const [loading, setLoading] = useState(false);
  const [fetchLoading, setFetchLoading] = useState(false);
  const [historyLoading, setHistoryLoading] = useState(false);
  const [selectedWork, setSelectedWork] = useState(null);
  const [searchTerm, setSearchTerm] = useState('');
  const [showScrollTop, setShowScrollTop] = useState(false);
  const [isSyncing, setIsSyncing] = useState(false);
  const [editingId, setEditingId] = useState(null); 

  // --- Map Popup State ---
  const [activeMap, setActiveMap] = useState(null); // stores { coords, title, village, category, id, isMulti }
  const [isMapExpanded, setIsMapExpanded] = useState(false);

  const [filterDate, setFilterDate] = useState(new Date().toLocaleDateString('en-CA'));
  
  const [formData, setFormData] = useState({
    date: new Date().toLocaleDateString('en-CA'),
    category: '',
    lineId: '',
    village: '',
    status: 'ปกติ',
    note: '',
    coords: '',
    subDistrict: '',
    instruction: '',
    workArea: ''
  });

  const SHEET_ID = '1nyed-wJWMFxX8VrHWC9KeF-8gpv3bq_a7VjhTZvHmIY';
  const SCRIPT_URL = 'https://script.google.com/macros/s/AKfycbwAOV1edJlIUpoGb5nGNAIrCY3aOz0HxwkYkx3uFOaeUvwSjvZiJNfM-OInFMR9CPZZtQ/exec'; 
  
  useEffect(() => {
    if (isLoggedIn) {
      fetchSheetData();
      fetchHistoryData();
    }
  }, [isLoggedIn]);

  useEffect(() => {
    const handleScroll = () => {
      setShowScrollTop(window.scrollY > 300);
    };
    window.addEventListener('scroll', handleScroll);
    return () => window.removeEventListener('scroll', handleScroll);
  }, []);

  const parseSheetDate = (dateVal) => {
    if (!dateVal) return '';
    if (typeof dateVal === 'string' && dateVal.includes('Date')) {
      const parts = dateVal.match(/\d+/g);
      if (parts && parts.length >= 3) {
        const year = parseInt(parts[0]);
        const month = parseInt(parts[1]); 
        const day = parseInt(parts[2]);
        const date = new Date(year, month, day);
        return date.toLocaleDateString('en-CA');
      }
    }
    return dateVal;
  };

  const fetchSheetData = async () => {
    setFetchLoading(true);
    try {
      const url = `https://docs.google.com/spreadsheets/d/${SHEET_ID}/gviz/tq?tqx=out:json&sheet=DATA`;
      const response = await fetch(url);
      const text = await response.text();
      const startIdx = text.indexOf('{');
      const endIdx = text.lastIndexOf('}');
      const jsonStr = text.substring(startIdx, endIdx + 1);
      const jsonData = JSON.parse(jsonStr);

      const rows = jsonData.table.rows.map(row => ({
        date: parseSheetDate(row.c[0]?.v),
        category: row.c[1]?.v || '', 
        lineId: row.c[2]?.v?.toString().trim() || '', 
        subDistrict: row.c[3]?.v || '', 
        workArea: row.c[4]?.v || '', 
        village: row.c[5]?.v || '', 
        note: row.c[6]?.v || '',
        status: row.c[7]?.v || '',
        instruction: row.c[8]?.v || '',
        coords: row.c[9]?.v || '', 
        isManual: false
      }));
      setSheetData(rows);
    } catch (error) {
      console.error("Error fetching DATA:", error);
    } finally {
      setFetchLoading(false);
    }
  };

  const fetchHistoryData = async () => {
    setHistoryLoading(true);
    try {
      const url = `https://docs.google.com/spreadsheets/d/${SHEET_ID}/gviz/tq?tqx=out:json&sheet=USEDATA`; 
      const response = await fetch(url);
      const text = await response.text();
      const startIdx = text.indexOf('{');
      const endIdx = text.lastIndexOf('}');
      const jsonStr = text.substring(startIdx, endIdx + 1);
      const jsonData = JSON.parse(jsonStr);

      const historyRows = jsonData.table.rows.map((row, index) => ({
        id: index + 2, 
        date: parseSheetDate(row.c[0]?.v),
        category: row.c[1]?.v || '',
        lineId: row.c[2]?.v?.toString().trim() || '',
        subDistrict: row.c[3]?.v || '',
        workArea: row.c[4]?.v || '',
        village: row.c[5]?.v || '',
        note: row.c[6]?.v || '',
        status: row.c[7]?.v || '',
        instruction: row.c[8]?.v || '',
        coords: row.c[9]?.v || '',
        recordedBy: row.c[10]?.v || ''
      }));

      setHistory(historyRows.sort((a, b) => new Date(b.date) - new Date(a.date)));
    } catch (error) {
      console.error("Error fetching USEDATA:", error);
    } finally {
      setHistoryLoading(false);
    }
  };

  const saveToGoogleSheets = async (data, action = 'INSERT') => {
    setIsSyncing(true);
    try {
      const payload = { ...data, action: action, isManual: false };
      await fetch(SCRIPT_URL, {
        method: 'POST',
        mode: 'no-cors',
        cache: 'no-cache',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(payload)
      });
      return true;
    } catch (error) {
      return false;
    } finally {
      setIsSyncing(false);
    }
  };

  const handleLogin = (e) => {
    e.preventDefault();
    setLoading(true);
    setTimeout(() => {
      if (loginForm.username && loginForm.password) {
        setUser({ username: loginForm.username, role: loginForm.username === 'admin' ? 'Admin' : 'User' });
        setIsLoggedIn(true);
      } else {
        alert("กรุณากรอกข้อมูลให้ครบถ้วน");
      }
      setLoading(false);
    }, 800);
  };

  const handleSelectWork = (work) => {
    setSelectedWork(work);
    setEditingId(null);
    setFormData({
      ...formData,
      date: new Date().toLocaleDateString('en-CA'),
      category: work.category || '',
      lineId: work.lineId || '',
      village: work.village || '',
      subDistrict: work.subDistrict || '',
      instruction: work.instruction || '',
      workArea: work.workArea || '',
      status: 'ปกติ', 
      note: '',
      coords: work.coords || ''
    });
    window.scrollTo({ top: 300, behavior: 'smooth' });
  };

  const handleEditHistory = (item) => {
    setSelectedWork({
      lineId: item.lineId,
      village: item.village,
      subDistrict: item.subDistrict,
      instruction: item.instruction,
      workArea: item.workArea,
      coords: item.coords
    });
    setEditingId(item.id);
    setFormData({
      date: item.date,
      category: item.category,
      lineId: item.lineId,
      village: item.village,
      subDistrict: item.subDistrict,
      instruction: item.instruction,
      workArea: item.workArea,
      status: item.status,
      note: item.note,
      coords: item.coords
    });
    window.scrollTo({ top: 300, behavior: 'smooth' });
  };

  const handleCompleteWork = async (item) => {
    if (window.confirm(`ยืนยันการเปลี่ยนสถานะสาย ${item.lineId} เป็น "เสร็จสิ้น"?`)) {
      setIsSyncing(true);
      const dataToUpdate = { 
        ...item, 
        status: 'เสร็จสิ้น', 
        rowId: item.id 
      };
      const success = await saveToGoogleSheets(dataToUpdate, 'UPDATE');
      if (success) {
        alert("บันทึกสถานะเสร็จสิ้นเรียบร้อยแล้ว");
        fetchHistoryData();
      } else {
        alert("ไม่สามารถอัปเดตสถานะได้");
      }
      setIsSyncing(false);
    }
  };

  const handleDeleteHistory = async (id) => {
    if (window.confirm("คุณต้องการลบข้อมูลนี้ใช่หรือไม่?")) {
      setIsSyncing(true);
      const success = await saveToGoogleSheets({ rowId: id }, 'DELETE');
      if (success) {
        alert("ลบข้อมูลเรียบร้อยแล้ว");
        if (activeMap && activeMap.id === id) setActiveMap(null);
        fetchHistoryData();
      } else {
        alert("ไม่สามารถลบข้อมูลได้");
      }
      setIsSyncing(false);
    }
  };

  const handleSave = async () => {
    if (!formData.lineId || !formData.village) {
      alert("กรุณาเลือกสายงานจดหน่วยก่อน");
      return;
    }
    const dataToSave = { 
      ...formData, 
      recordedBy: user.username,
      rowId: editingId 
    };
    
    const action = editingId ? 'UPDATE' : 'INSERT';
    const success = await saveToGoogleSheets(dataToSave, action);
    
    if (success) {
      await fetchHistoryData(); 
      setSelectedWork(null);
      setEditingId(null);
      alert(editingId ? "อัปเดตข้อมูลเรียบร้อยแล้ว!" : "บันทึกลง USEDATA เรียบร้อยแล้ว!");
      window.scrollTo({ top: 0, behavior: 'smooth' });
    } else {
      alert("เกิดข้อผิดพลาดในการเชื่อมต่อ");
    }
  };

  const isWorkDoneToday = (lineId) => {
    const today = new Date().toLocaleDateString('en-CA');
    const workEntry = history.find(item => item.lineId === lineId && item.date === today);
    return workEntry; 
  };

  const filteredData = sheetData.filter(item => {
    if (!searchTerm) return true;
    const searchLow = searchTerm.toLowerCase();
    const lineId = item.lineId.toLowerCase();
    const prefix = lineId.substring(0, 4);
    return prefix.includes(searchLow) || lineId.includes(searchLow) || item.village.toLowerCase().includes(searchLow);
  });

  const currentHistoryByDate = history.filter(item => item.date === filterDate);

  const groupedHistory = currentHistoryByDate.reduce((groups, item) => {
    const date = item.date;
    if (!groups[date]) groups[date] = [];
    groups[date].push(item);
    return groups;
  }, {});

  const sortedDates = Object.keys(groupedHistory).sort((a, b) => new Date(b) - new Date(a));

  // --- Map Component Logic ---
  const openMapPopup = (item, isMulti = false) => {
    if (isMulti) {
      setActiveMap({ coords: '', title: `งานทั้งหมดวันที่ ${filterDate}`, village: 'แสดงพิกัดรวบรวม', category: 'MULTI', id: null, isMulti: true });
    } else {
      setActiveMap({ 
        coords: item.coords, 
        title: item.lineId, 
        village: item.village, 
        category: item.category, 
        id: item.id || null, 
        isMulti: false 
      });
    }
    setIsMapExpanded(false);
  };

  const generateOverviewMapUrl = () => {
    const itemsWithCoords = currentHistoryByDate.filter(h => h.coords && h.coords.includes(','));
    if (itemsWithCoords.length === 0) return null;
    const center = itemsWithCoords[0].coords;
    return `https://maps.google.com/maps?q=${center}&z=14&output=embed`;
  };

  return (
    <div className="min-h-screen pb-20" style={{ backgroundColor: COLORS.bg, fontFamily: 'Mitr, sans-serif' }}>
      
      {/* Scroll Top Button */}
      {showScrollTop && (
        <button onClick={() => window.scrollTo({top: 0, behavior: 'smooth'})} className="fixed bottom-8 right-8 z-40 p-4 rounded-full shadow-2xl text-white transition-all transform hover:scale-110 active:scale-95" style={{ backgroundColor: COLORS.primary }}>
          <ArrowUp size={24} />
        </button>
      )}

      {/* --- Map Popup Modal --- */}
      {activeMap && (
        <div className="fixed inset-0 z-[100] flex items-center justify-center p-4 bg-black/70 backdrop-blur-md animate-in fade-in duration-300">
          <div className={`bg-white rounded-[2.5rem] shadow-2xl overflow-hidden transition-all duration-500 relative flex flex-col ${isMapExpanded ? 'w-full h-full' : 'w-full max-w-2xl h-[85vh]'}`}>
            
            {/* Modal Header Updated */}
            <div className="px-6 py-5 flex items-center justify-between border-b border-gray-100 bg-white z-10">
              <div className="flex items-center gap-4">
                <div className="p-3 bg-[#92C7CF]/10 rounded-2xl text-[#92C7CF]">
                  {activeMap.isMulti ? <MapIcon size={24} /> : <MapPin size={24} />}
                </div>
                <div>
                   <div className="flex items-center gap-2 mb-0.5">
                     <h3 className="font-black text-gray-800 text-xl uppercase leading-none tracking-tight">
                       {activeMap.title}
                     </h3>
                     {!activeMap.isMulti && (
                       <span className="text-[10px] bg-gray-100 px-2 py-0.5 rounded-full font-black text-gray-400 uppercase">
                         หมวด: {activeMap.category || '-'}
                       </span>
                     )}
                   </div>
                   <p className="text-xs font-bold text-gray-400 truncate max-w-[200px] sm:max-w-none">
                     {activeMap.village}
                   </p>
                </div>
              </div>
              <div className="flex items-center gap-1 sm:gap-2">
                <button 
                  onClick={() => setIsMapExpanded(!isMapExpanded)}
                  className="p-3 text-gray-400 hover:text-[#92C7CF] hover:bg-[#92C7CF]/5 rounded-2xl transition-all"
                >
                  {isMapExpanded ? <Minimize2 size={24} /> : <Maximize2 size={24} />}
                </button>
                <button 
                  onClick={() => setActiveMap(null)}
                  className="p-3 text-gray-400 hover:text-red-500 hover:bg-red-50 rounded-2xl transition-all"
                >
                  <X size={24} />
                </button>
              </div>
            </div>

            {/* Map iframe and Info Panel */}
            <div className="flex-1 flex flex-col bg-gray-100 relative overflow-hidden">
              {/* Map View */}
              <div className="flex-1 relative">
                <iframe
                  title="Google Map Popup"
                  width="100%"
                  height="100%"
                  style={{ border: 0 }}
                  loading="lazy"
                  src={activeMap.isMulti ? generateOverviewMapUrl() : `https://maps.google.com/maps?q=${activeMap.coords}&z=16&output=embed`}
                  allowFullScreen
                ></iframe>
              </div>

              {/* Bottom Info & Action Bar */}
              <div className="bg-white border-t border-gray-100 p-5 space-y-4">
                <div className="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                  <div className="flex items-start gap-3">
                    <div className="p-2 bg-gray-50 rounded-xl text-gray-400"><Navigation2 size={18} /></div>
                    <div>
                      <p className="text-[10px] font-black text-gray-300 uppercase tracking-widest leading-none mb-1">พิกัดจดหน่วย (Coordinates)</p>
                      <code className="text-sm font-bold text-gray-600 bg-gray-50 px-2 py-1 rounded-lg">
                        {activeMap.isMulti ? 'แสดงหลายตำแหน่ง' : (activeMap.coords || 'ไม่มีข้อมูลพิกัด')}
                      </code>
                    </div>
                  </div>
                  
                  {/* Delete Button inside Map Popup for individual items */}
                  {activeMap.id && (
                    <button 
                      onClick={() => handleDeleteHistory(activeMap.id)}
                      className="flex items-center gap-2 text-red-400 hover:text-red-600 font-bold text-sm px-4 py-2 hover:bg-red-50 rounded-xl transition-all w-fit"
                    >
                      <Trash2 size={16} /> ลบข้อมูลนี้
                    </button>
                  )}
                </div>

                {/* Primary Action Button (Navigate) */}
                <button 
                  onClick={() => {
                    const url = activeMap.isMulti 
                      ? `https://www.google.com/maps/dir/${currentHistoryByDate.filter(h => h.coords).map(h => h.coords).join('/')}`
                      : `https://www.google.com/maps/search/?api=1&query=${activeMap.coords}`;
                    window.open(url, '_blank');
                  }}
                  className="w-full py-4 bg-blue-500 text-white rounded-[1.5rem] font-black flex items-center justify-center gap-3 shadow-xl shadow-blue-500/20 hover:bg-blue-600 active:scale-[0.98] transition-all"
                >
                  <Navigation size={22} />
                  <span>เริ่มนำทางไปยัง {activeMap.isMulti ? 'ทุกจุดงาน' : 'จุดจดหน่วย'}</span>
                  <ExternalLink size={16} className="opacity-50" />
                </button>
              </div>
            </div>
          </div>
        </div>
      )}

      {/* Navbar */}
      <nav className="bg-white px-6 py-4 flex justify-between items-center sticky top-0 z-10 shadow-sm border-b border-gray-100">
        <div className="flex items-center gap-3">
          <BookOpen size={28} style={{ color: COLORS.primary }} />
          <span className="font-bold text-lg hidden sm:block uppercase tracking-wider text-gray-700">INSX DAILY MAP</span>
        </div>
        <div className="flex items-center gap-4">
          <div className="text-right">
            <p className="text-sm font-medium">{user?.username}</p>
            <p className="text-[10px] text-gray-400">Master: DATA | Write: USEDATA</p>
          </div>
          <button onClick={() => setIsLoggedIn(false)} className="p-2 text-gray-300 hover:text-red-400 transition-colors"><LogOut size={20} /></button>
        </div>
      </nav>

      {!isLoggedIn ? (
        <div className="min-h-[80vh] flex items-center justify-center p-4">
          <div className="bg-white p-8 rounded-[2rem] shadow-xl w-full max-w-md border-b-8" style={{ borderColor: COLORS.primary }}>
            <div className="text-center mb-8">
              <h1 className="text-2xl font-bold uppercase tracking-widest" style={{ color: COLORS.primary }}>LOGIN</h1>
              <p className="text-gray-400 text-sm">ระบบบันทึกจดหน่วย INSX</p>
            </div>
            <form onSubmit={handleLogin} className="space-y-4">
              <input type="text" placeholder="Username" className="w-full p-4 rounded-2xl bg-gray-50 outline-none ring-1 ring-gray-100 focus:ring-2 focus:ring-[#92C7CF]" onChange={(e) => setLoginForm({...loginForm, username: e.target.value})} required />
              <input type="password" placeholder="Password" className="w-full p-4 rounded-2xl bg-gray-50 outline-none ring-1 ring-gray-100 focus:ring-2 focus:ring-[#92C7CF]" onChange={(e) => setLoginForm({...loginForm, password: e.target.value})} required />
              <button type="submit" className="w-full py-4 rounded-2xl text-white font-bold transition-all shadow-lg active:scale-95" style={{ backgroundColor: COLORS.primary }}>
                {loading ? 'กำลังเข้าสู่ระบบ...' : 'เข้าสู่ระบบ'}
              </button>
            </form>
          </div>
        </div>
      ) : (
        <main className="max-w-5xl mx-auto p-4 md:p-8 space-y-6">
          
          <section className="bg-white p-6 rounded-[2.5rem] shadow-sm border border-gray-100">
            <div className="flex flex-col md:flex-row md:items-center justify-between gap-4 mb-8">
              <div className="flex items-center gap-3">
                <div className="p-3 bg-[#92C7CF]/10 rounded-2xl">
                  <Search size={24} style={{ color: COLORS.primary }} />
                </div>
                <div>
                  <h2 className="font-black text-gray-800 text-xl leading-tight">ค้นหาสายจดหน่วย</h2>
                  <p className="text-[10px] text-gray-400 font-bold uppercase tracking-wider">Master Data: ข้อมูลสายจดหน่วยพื้นฐาน</p>
                </div>
              </div>
              <div className="relative w-full md:w-96">
                <input 
                  type="text" 
                  placeholder="พิมพ์ 4 ตัวหน้า/หลัง หรือ ชื่อหมู่บ้าน..."
                  className="w-full pl-12 pr-4 py-4 rounded-[1.5rem] bg-[#FBF9F1] text-base font-bold outline-none ring-2 ring-transparent focus:ring-[#92C7CF] transition-all placeholder:font-normal placeholder:text-gray-300"
                  value={searchTerm}
                  onChange={(e) => setSearchTerm(e.target.value)}
                />
                <Search className="absolute left-4 top-1/2 -translate-y-1/2 text-gray-300" size={20} />
                {searchTerm && (
                  <button onClick={() => setSearchTerm('')} className="absolute right-4 top-1/2 -translate-y-1/2 text-gray-300 hover:text-gray-500">
                    <X size={18} />
                  </button>
                )}
              </div>
            </div>

            <div className="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-4 max-h-[450px] overflow-y-auto pr-2 custom-scrollbar">
              {filteredData.map((item, idx) => {
                const workEntry = isWorkDoneToday(item.lineId);
                const isDone = workEntry?.status === 'เสร็จสิ้น';
                const isDoing = workEntry && workEntry.status !== 'เสร็จสิ้น';
                const isSelected = selectedWork?.lineId === item.lineId && !editingId;
                
                return (
                  <button
                    key={idx}
                    onClick={() => handleSelectWork(item)}
                    className={`group flex flex-col p-5 rounded-[2rem] text-left transition-all relative border-2 ${isSelected ? 'border-[#92C7CF] bg-[#F1F8F9] scale-95' : 'border-transparent bg-[#FBF9F1] hover:bg-white hover:shadow-lg hover:border-gray-50'}`}
                  >
                    {(isDone || isDoing) && (
                      <div className={`absolute top-3 right-3 rounded-full p-0.5 shadow-sm z-10 ${isDone ? 'text-green-500 bg-white' : 'text-amber-500 bg-white'}`}>
                        <CheckCircle2 size={18} fill="white" />
                      </div>
                    )}
                    
                    <div className="mb-3">
                       <p className="text-[9px] font-black text-gray-400 uppercase tracking-widest mb-1 group-hover:text-[#92C7CF] transition-colors">สายจดหน่วย</p>
                       <div className={`font-black text-2xl tracking-tighter uppercase ${isDone ? 'text-green-600' : isDoing ? 'text-amber-600' : 'text-gray-800'}`}>
                          {item.lineId}
                       </div>
                    </div>

                    <div className="mt-auto pt-3 border-t border-gray-200/50">
                       <p className="text-[9px] font-black text-gray-400 uppercase tracking-widest mb-1">หมู่บ้าน</p>
                       <div className="font-bold text-gray-700 text-sm line-clamp-2 leading-snug">
                          {item.village || '-'}
                       </div>
                       <div className="text-[10px] text-gray-400 mt-1 font-medium">{item.subDistrict}</div>
                    </div>
                  </button>
                );
              })}
            </div>
          </section>

          {selectedWork && (
            <div className="grid grid-cols-1 lg:grid-cols-3 gap-6 animate-in fade-in slide-in-from-bottom-6 duration-500">
              <section className="lg:col-span-2 bg-white p-8 rounded-[2.5rem] shadow-sm border border-gray-100 relative">
                <button 
                  onClick={() => { setSelectedWork(null); setEditingId(null); }} 
                  className="absolute top-6 right-6 p-2 text-gray-300 hover:text-red-400 transition-colors"
                >
                  <X size={28} />
                </button>
                
                <div className="mb-8 flex items-center gap-4">
                  <div className="w-16 h-16 bg-[#92C7CF] text-white flex items-center justify-center rounded-[1.5rem] font-black text-xl shadow-lg shadow-[#92C7CF]/20 uppercase">
                    {editingId ? <Edit2 size={24} /> : selectedWork.lineId.substring(0, 4)}
                  </div>
                  <div>
                    <h3 className="font-black text-2xl text-gray-800 uppercase">
                      {editingId ? 'แก้ไขข้อมูลงาน' : `บันทึกงานสาย ${selectedWork.lineId}`}
                    </h3>
                    <p className="text-gray-500 font-medium">{selectedWork.village} • {selectedWork.subDistrict}</p>
                  </div>
                </div>
                
                <div className="grid grid-cols-1 sm:grid-cols-2 gap-5 mb-8">
                  <div className="space-y-1.5">
                    <label className="text-[10px] font-black text-gray-400 uppercase tracking-widest ml-1">วันที่ดำเนินการ</label>
                    <input type="date" className="w-full p-4 rounded-2xl bg-[#FBF9F1] border-none outline-none font-bold text-gray-700" value={formData.date} onChange={(e) => setFormData({...formData, date: e.target.value})} />
                  </div>
                  <div className="space-y-1.5">
                    <label className="text-[10px] font-black text-gray-400 uppercase tracking-widest ml-1">สถานะมิเตอร์</label>
                    <select className="w-full p-4 rounded-2xl bg-[#FBF9F1] border-none outline-none font-bold text-gray-700 appearance-none" value={formData.status} onChange={(e) => setFormData({...formData, status: e.target.value})}>
                      <option value="ปกติ">ปกติ</option>
                      <option value="พบปัญหา">พบปัญหาหน้างาน</option>
                      <option value="มิเตอร์เสีย">มิเตอร์ชำรุด</option>
                      <option value="บ้านปิด">บ้านปิด/จดไม่ได้</option>
                      <option value="เสร็จสิ้น">เสร็จสิ้นแล้ว</option>
                    </select>
                  </div>
                  <div className="sm:col-span-2 space-y-1.5">
                    <label className="text-[10px] font-black text-gray-400 uppercase tracking-widest ml-1">บันทึกเพิ่มเติม</label>
                    <textarea placeholder="ระบุรายละเอียดเพิ่มเติม..." className="w-full p-4 rounded-2xl bg-[#FBF9F1] border-none outline-none font-bold text-gray-700 min-h-[120px]" value={formData.note} onChange={(e) => setFormData({...formData, note: e.target.value})} />
                  </div>
                </div>
                
                <button 
                  onClick={handleSave} 
                  disabled={isSyncing} 
                  className="w-full py-5 rounded-[1.5rem] text-white font-black text-xl flex items-center justify-center gap-3 shadow-xl active:scale-95 transition-all disabled:opacity-50 disabled:scale-100" 
                  style={{ backgroundColor: editingId ? '#AAD7D9' : COLORS.primary }}
                >
                  {isSyncing ? <RefreshCw className="animate-spin" /> : <Save size={24} />}
                  {isSyncing ? 'กำลังส่งข้อมูล...' : (editingId ? 'บันทึกการแก้ไข' : 'ยืนยันบันทึกงาน')}
                </button>
              </section>

              <aside className="space-y-6">
                <div className="bg-white p-6 rounded-[2.5rem] shadow-sm border border-gray-100">
                   <div className="flex items-center gap-2 text-gray-800 font-black border-b border-gray-50 pb-3 mb-4"><Info size={20} style={{ color: COLORS.primary }} /> <span>รายละเอียดสาย</span></div>
                   <div className="space-y-5">
                      <div>
                        <p className="text-gray-400 text-[10px] uppercase font-black tracking-widest mb-1">เขตพื้นที่รับผิดชอบ</p>
                        <p className="text-gray-800 font-bold text-lg leading-tight">{formData.workArea || '-'}</p>
                      </div>
                      <div className="p-4 bg-amber-50 rounded-[1.5rem] border border-amber-100/50">
                        <p className="text-amber-600 text-[10px] font-black uppercase tracking-widest mb-1 flex items-center gap-1"><AlertCircle size={12}/> ข้อแนะนำ</p>
                        <p className="text-amber-900 font-medium text-xs leading-relaxed italic">{formData.instruction || 'ดำเนินการจดหน่วยตามปกติ'}</p>
                      </div>
                      {formData.coords && (
                        <button onClick={() => openMapPopup(formData)} className="w-full py-4 bg-blue-500 text-white rounded-[1.2rem] font-black flex items-center justify-center gap-2 text-sm shadow-lg shadow-blue-500/20 hover:bg-blue-600 transition-all">
                           <Navigation2 size={20} /> ดูแผนที่จุดจดหน่วย
                        </button>
                      )}
                   </div>
                </div>
              </aside>
            </div>
          )}

          {/* Map Overview Header */}
          {currentHistoryByDate.length > 0 && (
            <section className="bg-gradient-to-br from-[#92C7CF] to-[#AAD7D9] p-6 rounded-[2.5rem] shadow-lg text-white">
              <div className="flex flex-col sm:flex-row justify-between items-center gap-4">
                <div className="flex items-center gap-4">
                   <div className="w-12 h-12 bg-white/20 backdrop-blur rounded-2xl flex items-center justify-center">
                      <MapIcon size={24} />
                   </div>
                   <div>
                      <h2 className="font-black text-xl uppercase leading-none">ภาพรวมแผนที่งานวันนี้</h2>
                      <p className="text-[10px] font-bold opacity-80 uppercase tracking-widest mt-1">
                        รวบรวมพิกัดจาก {currentHistoryByDate.filter(h => h.coords).length} จุดงานที่บันทึกแล้ว
                      </p>
                   </div>
                </div>
                <button 
                  onClick={() => openMapPopup(null, true)}
                  className="px-6 py-3 bg-white text-[#92C7CF] font-black rounded-2xl shadow-sm hover:bg-gray-50 transition-all active:scale-95 flex items-center gap-2 text-sm"
                >
                  <Maximize2 size={18} /> เปิดดูแผนที่รวม
                </button>
              </div>
            </section>
          )}

          {/* History List */}
          <section className="bg-white p-8 rounded-[2.5rem] shadow-sm border border-gray-100">
            <div className="flex flex-col sm:flex-row justify-between items-start sm:items-center gap-4 mb-8">
              <div>
                <h2 className="font-black text-2xl text-gray-800 flex items-center gap-3">
                  <Layers size={28} style={{ color: COLORS.primary }} /> งานที่บันทึกแล้ว
                </h2>
                <p className="text-[10px] text-gray-400 font-black uppercase tracking-widest mt-1">รายการงานที่ส่งข้อมูลเข้า USEDATA แล้ว</p>
              </div>
              <div className="flex gap-2 bg-gray-50 p-1 rounded-2xl border border-gray-100">
                 <input type="date" className="p-2 bg-transparent text-xs font-bold outline-none text-gray-600" value={filterDate} onChange={(e) => setFilterDate(e.target.value)} />
                 <button onClick={fetchHistoryData} className="p-2 bg-white rounded-xl text-[#92C7CF] shadow-sm hover:text-[#AAD7D9] transition-colors"><RefreshCw size={18} /></button>
              </div>
            </div>

            {historyLoading ? (
              <div className="py-20 flex flex-col items-center gap-3 opacity-30">
                <RefreshCw size={40} className="animate-spin" />
                <p className="font-bold">กำลังอัปเดต...</p>
              </div>
            ) : (
              <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-5">
                {sortedDates.length === 0 ? (
                  <div className="col-span-full py-20 bg-[#FBF9F1] rounded-[2.5rem] border-2 border-dashed border-gray-200 text-center flex flex-col items-center justify-center gap-3">
                    <div className="w-16 h-16 bg-white rounded-full flex items-center justify-center text-gray-200 shadow-sm"><Calendar size={32} /></div>
                    <p className="text-gray-400 font-bold italic">ไม่พบข้อมูลในวันที่เลือก</p>
                  </div>
                ) : (
                  sortedDates.map(date => groupedHistory[date].map(item => (
                    <div key={item.id} className="p-5 bg-white rounded-[2rem] border border-gray-100 shadow-sm flex flex-col gap-4 group hover:shadow-xl transition-all hover:-translate-y-1 relative overflow-hidden">
                      <div className="flex items-center justify-between">
                        <div className="flex gap-4 items-center overflow-hidden">
                          <div className={`min-w-[48px] h-[48px] rounded-[1rem] flex items-center justify-center font-black text-sm border uppercase ${item.id === editingId ? 'bg-amber-100 text-amber-600 border-amber-200' : 'bg-[#FBF9F1] text-[#92C7CF] border-gray-50'}`}>
                            {item.lineId.substring(0, 4)}
                          </div>
                          <div className="overflow-hidden">
                             <div className="flex items-center gap-2">
                               <span className="font-black text-gray-800 text-sm truncate uppercase">{item.lineId}</span>
                               <span className={`text-[8px] px-2 py-0.5 rounded-full font-black uppercase tracking-tighter shrink-0 ${item.status === 'ปกติ' ? 'bg-green-100 text-green-600' : item.status === 'เสร็จสิ้น' ? 'bg-blue-100 text-blue-600' : 'bg-red-100 text-red-600'}`}>{item.status}</span>
                             </div>
                             <div className="text-[10px] text-gray-400 mt-1 font-bold flex items-center gap-1.5 uppercase truncate">
                               <UserIcon size={10} /> {item.recordedBy} <span className="text-gray-200">|</span> <Clock size={10} /> {item.date}
                             </div>
                          </div>
                        </div>
                      </div>

                      <div className="px-1">
                        <p className="text-[10px] text-gray-500 font-medium line-clamp-1 italic">{item.village}</p>
                      </div>

                      <div className="flex flex-wrap items-center gap-2 pt-3 border-t border-gray-50">
                        {item.coords && (
                          <button onClick={() => openMapPopup(item)} className="flex-1 min-w-[70px] py-2 bg-blue-50 text-blue-500 rounded-xl hover:bg-blue-100 transition-colors flex justify-center items-center gap-1 text-[10px] font-black uppercase">
                             <MapPin size={14} /> แผนที่
                          </button>
                        )}
                        
                        {item.status !== 'เสร็จสิ้น' && (
                          <button onClick={() => handleCompleteWork(item)} className="flex-1 min-w-[70px] py-2 bg-green-50 text-green-600 rounded-xl hover:bg-green-100 transition-colors flex justify-center items-center gap-1 text-[10px] font-black uppercase">
                             <Check size={14} /> เสร็จสิ้น
                          </button>
                        )}

                        <button onClick={() => handleEditHistory(item)} className="flex-1 min-w-[70px] py-2 bg-amber-50 text-amber-600 rounded-xl hover:bg-amber-100 transition-colors flex justify-center items-center gap-1 text-[10px] font-black uppercase">
                           <Edit2 size={14} /> แก้ไข
                        </button>
                        <button onClick={() => handleDeleteHistory(item.id)} className="flex-1 min-w-[70px] py-2 bg-red-50 text-red-500 rounded-xl hover:bg-red-100 transition-colors flex justify-center items-center gap-1 text-[10px] font-black uppercase">
                           <Trash2 size={14} /> ลบ
                        </button>
                      </div>
                    </div>
                  )))
                )}
              </div>
            )}
          </section>
        </main>
      )}
    </div>
  );
};

export default App;
