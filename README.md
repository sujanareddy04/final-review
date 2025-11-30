import React, { useEffect, useState } from "react";
import { motion } from "framer-motion";

/*
 Indian Heritage Explorer - single-file core app
 Tailwind classes used for styling.
*/

// --- Sample data ---
const SAMPLE_MONUMENTS = [
  {
    id: "taj-mahal",
    name: "Taj Mahal",
    location: "Agra, Uttar Pradesh",
    era: "Mughal (1632–1653)",
    description:
      "An ivory-white marble mausoleum built by Emperor Shah Jahan in memory of Mumtaz Mahal. Considered an architectural masterpiece and UNESCO World Heritage Site.",
    images: [
      "/images/taj-1.jpg",
      "/images/taj-2.jpg",
      "/images/taj-3.jpg",
    ],
    tags: ["Mughal", "UNESCO", "Architecture"],
  },
  {
    id: "qutub-minar",
    name: "Qutub Minar",
    location: "Delhi",
    era: "Delhi Sultanate (1192)",
    description:
      "A 73-meter tapering tower of five storeys, built of red sandstone and marble. The Qutub complex holds the Iron Pillar and Alai Darwaza.",
    images: ["/images/qutub-1.jpg", "/images/qutub-2.jpg"],
    tags: ["Sultanate", "Minaret"],
  },
  {
    id: "hampi",
    name: "Hampi",
    location: "Karnataka",
    era: "Vijayanagara Empire (14th–16th century)",
    description:
      "Ruins of a magnificent city set among boulder-strewn hills—the Vijayanagara Empire's capital, now a UNESCO World Heritage Site.",
    images: ["/images/hampi-1.jpg"],
    tags: ["Ruins", "UNESCO", "Empire"],
  },
];

// --- Utilities ---
const saveToStorage = (key, value) =>
  localStorage.setItem(key, JSON.stringify(value));
const loadFromStorage = (key, fallback) => {
  try {
    const v = localStorage.getItem(key);
    return v ? JSON.parse(v) : fallback;
  } catch (e) {
    return fallback;
  }
};

// --- UI Components ---
function Header({ onRoleToggle, role }) {
  return (
    <header className="bg-gradient-to-r from-indigo-600 to-emerald-500 text-white p-6 shadow-lg">
      <div className="max-w-6xl mx-auto flex items-center justify-between">
        <h1 className="text-2xl md:text-3xl font-extrabold">Indian Heritage Explorer</h1>
        <div className="flex items-center gap-4">
          <div className="hidden md:flex gap-2 text-sm opacity-90">
            <span className="px-3 py-1 rounded-full bg-white/10">Culture</span>
            <span className="px-3 py-1 rounded-full bg-white/10">Monuments</span>
            <span className="px-3 py-1 rounded-full bg-white/10">Virtual Tours</span>
          </div>
          <RoleSelector onChange={onRoleToggle} role={role} />
        </div>
      </div>
    </header>
  );
}

function RoleSelector({ onChange, role }) {
  const roles = ["Visitor", "Cultural Enthusiast", "Content Creator", "Tour Guide", "Admin"];
  return (
    <select
      value={role}
      onChange={(e) => onChange(e.target.value)}
      className="bg-white text-sm rounded-md px-3 py-1 text-gray-800"
    >
      {roles.map((r) => (
        <option key={r} value={r}>
          {r}
        </option>
      ))}
    </select>
  );
}

function SearchBar({ value, onChange }) {
  return (
    <div className="flex items-center gap-3">
      <input
        value={value}
        onChange={(e) => onChange(e.target.value)}
        placeholder="Search monuments, locations, eras, tags..."
        className="w-full md:w-96 px-4 py-2 rounded-lg border bg-white/80"
      />
    </div>
  );
}

function MonumentCard({ m, onOpenTour, onEdit, role }) {
  return (
    <motion.article whileHover={{ y: -6 }} className="bg-white rounded-2xl shadow p-4 flex flex-col">
      <div className="h-44 rounded-lg overflow-hidden bg-gray-200 flex items-center justify-center">
        {/* placeholder image area */}
        <span className="text-sm text-gray-600">Image: {m.name}</span>
      </div>
      <h3 className="mt-3 font-semibold text-lg">{m.name}</h3>
      <p className="text-sm text-gray-600">{m.location} • {m.era}</p>
      <p className="mt-2 text-gray-700 text-sm line-clamp-3">{m.description}</p>
      <div className="mt-3 flex gap-2 items-center">
        <button
          onClick={() => onOpenTour(m)}
          className="px-3 py-1 rounded-md bg-indigo-600 text-white text-sm"
        >
          Virtual Tour
        </button>
        {role === "Admin" || role === "Content Creator" ? (
          <button
            onClick={() => onEdit(m)}
            className="px-3 py-1 rounded-md bg-gray-100 text-sm border"
          >
            Edit
          </button>
        ) : null}
        <div className="ml-auto text-xs text-gray-500">{m.tags.join(", ")}</div>
      </div>
    </motion.article>
  );
}

function VirtualTourModal({ monument, onClose }) {
  const [index, setIndex] = useState(0);
  if (!monument) return null;
  return (
    <div className="fixed inset-0 z-50 flex items-center justify-center bg-black/60 p-6">
      <motion.div
        initial={{ scale: 0.9, opacity: 0 }}
        animate={{ scale: 1, opacity: 1 }}
        className="bg-white rounded-2xl max-w-4xl w-full p-4 shadow-2xl"
      >
        <div className="flex items-start gap-4">
          <div className="w-2/3">
            <div className="h-72 bg-gray-100 rounded-lg flex items-center justify-center">
              <div className="text-gray-500">(360° Viewer placeholder) {monument.images[index]}</div>
            </div>
            <div className="mt-3 flex gap-2">
              {monument.images.map((src, i) => (
                <button
                  key={src}
                  onClick={() => setIndex(i)}
                  className={px-2 py-1 rounded-md text-sm border ${i === index ? 'bg-indigo-600 text-white' : 'bg-white'}}>
                  {i + 1}
                </button>
              ))}
            </div>
          </div>
          <div className="w-1/3">
            <h2 className="font-bold text-xl">{monument.name}</h2>
            <p className="text-sm text-gray-600">{monument.location} • {monument.era}</p>
            <p className="mt-3 text-gray-700 text-sm">{monument.description}</p>
            <div className="mt-4">
              <h3 className="font-medium">Tour Guide Notes</h3>
              <p className="text-xs text-gray-600 mt-2">This is a sample virtual tour. Tour Guides can add timed notes, audio narration, and quizzes for users to enhance learning.</p>
            </div>
            <div className="mt-6 flex justify-end gap-2">
              <button onClick={onClose} className="px-3 py-1 rounded-md border">Close</button>
            </div>
          </div>
        </div>
      </motion.div>
    </div>
  );
}

function AdminPanel({ monuments, setMonuments }) {
  const [log, setLog] = useState([]);
  useEffect(() => {
    setLog((l) => [Loaded ${monuments.length} monuments, ...l].slice(0, 20));
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, []);
  return (
    <section className="bg-white rounded-xl shadow p-4">
      <h2 className="font-semibold">Admin Panel</h2>
      <p className="text-sm text-gray-600 mt-1">Manage content and users, verify data accuracy, and moderate discussions.</p>
      <div className="mt-3 grid md:grid-cols-2 gap-3">
        <div className="p-3 border rounded">
          <h3 className="font-medium">Data sanity check</h3>
          <p className="text-xs text-gray-500 mt-1">Run checks, spot missing images or tag inconsistencies.</p>
          <button
            onClick={() => {
              const missingImages = monuments.filter(m => !m.images || m.images.length === 0);
              setLog((l) => [Missing images: ${missingImages.length}, ...l].slice(0, 20));
              alert(Found ${missingImages.length} monuments missing images.);
            }}
            className="mt-3 px-3 py-1 rounded bg-indigo-600 text-white text-sm"
          >
            Run quick check
          </button>
        </div>
        <div className="p-3 border rounded">
          <h3 className="font-medium">Moderation log</h3>
          <div className="mt-2 h-28 overflow-auto text-xs bg-gray-50 rounded p-2">
            {log.map((l, i) => (
              <div key={i} className="text-gray-700">• {l}</div>
            ))}
          </div>
        </div>
      </div>
    </section>
  );
}

function CreatorPanel({ onAdd }) {
  const [form, setForm] = useState({ name: "", location: "", era: "", description: "", tags: "" });
  return (
    <section className="bg-white rounded-xl shadow p-4">
      <h2 className="font-semibold">Content Creator</h2>
      <p className="text-sm text-gray-600 mt-1">Create and update educational content and virtual tour assets.</p>
      <div className="mt-3 space-y-2">
        <input value={form.name} onChange={(e)=>setForm({...form,name:e.target.value})} placeholder="Name" className="w-full p-2 border rounded"/>
        <input value={form.location} onChange={(e)=>setForm({...form,location:e.target.value})} placeholder="Location" className="w-full p-2 border rounded"/>
        <input value={form.era} onChange={(e)=>setForm({...form,era:e.target.value})} placeholder="Era" className="w-full p-2 border rounded"/>
        <textarea value={form.description} onChange={(e)=>setForm({...form,description:e.target.value})} placeholder="Short description" className="w-full p-2 border rounded"/>
        <input value={form.tags} onChange={(e)=>setForm({...form,tags:e.target.value})} placeholder="comma-separated tags" className="w-full p-2 border rounded"/>
        <div className="flex justify-end">
          <button onClick={()=>{
            if(!form.name) return alert('Please add a name');
            onAdd({
              id: form.name.toLowerCase().replace(/[^a-z0-9]+/g,'-'),
              name: form.name,
              location: form.location,
              era: form.era,
              description: form.description,
              images: [],
              tags: form.tags.split(',').map(t=>t.trim()).filter(Boolean)
            });
            setForm({name:'',location:'',era:'',description:'',tags:''})
          }} className="px-3 py-1 bg-emerald-600 text-white rounded">Add Monument</button>
        </div>
      </div>
    </section>
  );
}

function TourGuidePanel({ monument }) {
  return (
    <section className="bg-white rounded-xl shadow p-4">
      <h2 className="font-semibold">Tour Guide Tools</h2>
      <p className="text-sm text-gray-600 mt-1">Add narration notes, mark points of interest, and answer user queries in real-time.</p>
      <div className="mt-3">
        <label className="text-xs text-gray-600">Selected Monument</label>
        <div className="mt-1 p-3 border rounded bg-gray-50 text-sm">{monument ? monument.name : 'No monument selected'}</div>
        <div className="mt-3 text-sm text-gray-500">Quick tip: upload short audio clips for narration and attach timestamps for a richer virtual tour.</div>
      </div>
    </section>
  );
}

// --- Main App ---
export default function IndianHeritageApp() {
  const [role, setRole] = useState(loadFromStorage('ih_role','Visitor'));
  const [monuments, setMonuments] = useState(loadFromStorage('ih_monuments', SAMPLE_MONUMENTS));
  const [query, setQuery] = useState('');
  const [activeTour, setActiveTour] = useState(null);
  const [selected, setSelected] = useState(null);

  useEffect(()=> saveToStorage('ih_monuments', monuments), [monuments]);
  useEffect(()=> saveToStorage('ih_role', role), [role]);

  const filtered = monuments.filter(m => (
    [m.name, m.location, m.era, ...(m.tags||[])].join(' | ').toLowerCase().includes(query.toLowerCase())
  ));

  function handleAdd(m) {
    setMonuments((s)=>[m, ...s]);
    alert(${m.name} added to collection.);
  }

  function handleEdit(updated) {
    setMonuments((s)=> s.map(m=>m.id===updated.id?updated:m));
    alert('Saved changes');
  }

  function handleDelete(id) {
    if(!confirm('Delete this monument?')) return;
    setMonuments((s)=> s.filter(m=>m.id!==id));
  }

  return (
    <div className="min-h-screen bg-gradient-to-b from-gray-50 to-white">
      <Header onRoleToggle={setRole} role={role} />
      <main className="max-w-6xl mx-auto p-6 grid gap-6">
        <section className="grid md:grid-cols-3 gap-4 items-start">
          <div className="md:col-span-2 bg-white rounded-xl shadow p-4">
            <div className="flex items-center justify-between">
              <h2 className="font-semibold">Explore monuments</h2>
              <div className="flex items-center gap-3">
                <SearchBar value={query} onChange={setQuery} />
              </div>
            </div>
            <div className="mt-4 grid sm:grid-cols-2 lg:grid-cols-3 gap-4">
              {filtered.map(m => (
                <MonumentCard key={m.id} m={m} onOpenTour={(m)=>{setActiveTour(m); setSelected(m)}} onEdit={(m)=>{ setSelected(m); }} role={role} />
              ))}
            </div>
          </div>
          <aside className="space-y-4">
            {role === 'Admin' && <AdminPanel monuments={monuments} setMonuments={setMonuments} />}
            {role === 'Content Creator' && <CreatorPanel onAdd={handleAdd} />}
            <TourGuidePanel monument={selected} />
            <section className="bg-white rounded-xl shadow p-4">
              <h3 className="font-medium">Quick Facts</h3>
              <p className="text-xs text-gray-600 mt-2">Tap a monument's "Virtual Tour" to open an interactive modal with guided content. Content Creators can add tours and Admins moderate them.</p>
            </section>
          </aside>
        </section>

        <section className="grid md:grid-cols-2 gap-4">
          <div className="bg-white rounded-xl shadow p-4">
            <h2 className="font-semibold">Interactive Map (placeholder)</h2>
            <p className="text-sm text-gray-600 mt-2">A full build would include a map (Leaflet / Google Maps) with markers, clustering, and region filters. Click markers to open tours.</p>
          </div>
          <div className="bg-white rounded-xl shadow p-4">
            <h2 className="font-semibold">Discussion & Cultural Chats</h2>
            <p className="text-sm text-gray-600 mt-2">Community discussions help users exchange notes on festivals, cuisine, language, and local customs. Moderation tools are available in the Admin panel.</p>
          </div>
        </section>

        <footer className="text-center text-sm text-gray-500 py-6">Built with ❤ to inspire awareness of Indian culture, heritage and monuments.</footer>
      </main>

      {activeTour && <VirtualTourModal monument={activeTour} onClose={()=>setActiveTour(null)} />}
    </div>
  );
}
