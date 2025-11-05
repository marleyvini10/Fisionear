# Fisionear
sistema de gestão de fisioterapia.
mkdir -Force src

Set-Content -Path .\src\App.jsx -Value @'
import React, { useState, useEffect } from "react";
import { BrowserRouter, Routes, Route, Link, useNavigate } from "react-router-dom";

const STORAGE_KEY = "clinica.v1";
function loadData() {
  try {
    const raw = localStorage.getItem(STORAGE_KEY);
    if (!raw) return null;
    return JSON.parse(raw);
  } catch { return null; }
}
function saveData(data) {
  try { localStorage.setItem(STORAGE_KEY, JSON.stringify(data)); } catch {}
}

export default function App() {
  const initial = loadData() || {
    pacientes: [
      { id: 1, nome: "João Silva", idade: 32, status: "Em atendimento" },
      { id: 2, nome: "Maria Santos", idade: 28, status: "Aguardando" },
    ],
    fisioterapeutas: [
      { id: 101, nome: "Paula Rodrigues", registro: "FIS-001", telefone: "11 9xxxx-xxxx" }
    ]
  };

  const [data, setData] = useState(initial);
  useEffect(() => { saveData(data); }, [data]);

  const adicionarFisio = (fisio) =>
    setData((prev) => ({ ...prev, fisioterapeutas: [...prev.fisioterapeutas, fisio] }));

  const adicionarPaciente = (paciente) =>
    setData((prev) => ({ ...prev, pacientes: [...prev.pacientes, paciente] }));

  return (
    <BrowserRouter>
      <div style={styles.app}>
        <Sidebar />
        <div style={styles.main}>
          <Header />
          <div style={styles.container}>
            <Routes>
              <Route path="/" element={<Home data={data} />} />
              <Route path="/pacientes" element={<Pacientes data={data} adicionarPaciente={adicionarPaciente} />} />
              <Route path="/cadastro-fisio" element={<CadastroFisio adicionarFisio={adicionarFisio} />} />
              <Route path="*" element={<Home data={data} />} />
            </Routes>
          </div>
        </div>
      </div>
    </BrowserRouter>
  );
}

function Header() {
  return <header style={styles.header}>Sistema Clínica - Fisio</header>;
}

function Sidebar() {
  return (
    <aside style={styles.sidebar}>
      <h2 style={{ margin: 0 }}>Clínica</h2>
      <nav style={{ marginTop: 12, display: "flex", flexDirection: "column", gap: 8 }}>
        <Link to="/" style={styles.link}>Dashboard</Link>
        <Link to="/pacientes" style={styles.link}>Pacientes</Link>
        <Link to="/cadastro-fisio" style={styles.link}>Cadastrar Fisioterapeuta</Link>
      </nav>
    </aside>
  );
}

function Home({ data }) {
  return (
    <div style={styles.card}>
      <h1>Dashboard</h1>
      <div style={{ display: "flex", gap: 12, marginTop: 12 }}>
        <small style={styles.stat}>Pacientes<br /><b>{data.pacientes.length}</b></small>
        <small style={styles.stat}>Fisioterapeutas<br /><b>{data.fisioterapeutas.length}</b></small>
      </div>
    </div>
  );
}

function Pacientes({ data, adicionarPaciente }) {
  const [form, setForm] = useState({ nome: "", idade: "", status: "Aguardando" });

  function handleChange(e) {
    setForm({ ...form, [e.target.name]: e.target.value });
  }

  function handleSubmit(e) {
    e.preventDefault();
    if (!form.nome || !form.idade) return alert("Preencha nome e idade");
    const novo = { id: Date.now(), nome: form.nome, idade: Number(form.idade), status: form.status };
    adicionarPaciente(novo);
    setForm({ nome: "", idade: "", status: "Aguardando" });
    alert("Paciente adicionado");
  }

  return (
    <div>
      <h2>Lista de Pacientes</h2>

      <div style={{ marginTop: 8, marginBottom: 12 }}>
        <form onSubmit={handleSubmit} style={styles.form}>
          <input name="nome" placeholder="Nome" value={form.nome} onChange={handleChange} style={styles.input} />
          <input name="idade" placeholder="Idade" value={form.idade} onChange={handleChange} style={styles.input} />
          <select name="status" value={form.status} onChange={handleChange} style={styles.input}>
            <option>Aguardando</option>
            <option>Em atendimento</option>
            <option>Finalizado</option>
          </select>
          <button type="submit" style={styles.btn}>Adicionar Paciente</button>
        </form>
      </div>

      <table style={styles.table}>
        <thead><tr><th>Nome</th><th>Idade</th><th>Status</th></tr></thead>
        <tbody>
          {data.pacientes.map((p) => (
            <tr key={p.id}>
              <td>{p.nome}</td>
              <td>{p.idade}</td>
              <td>{p.status}</td>
            </tr>
          ))}
        </tbody>
      </table>
    </div>
  );
}

function CadastroFisio({ adicionarFisio }) {
  const nav = useNavigate();
  const [form, setForm] = useState({ nome: "", registro: "", telefone: "" });

  function handleChange(e) {
    setForm({ ...form, [e.target.name]: e.target.value });
  }

  function handleSubmit(e) {
    e.preventDefault();
    if (!form.nome || !form.registro) return alert("Preencha nome e registro");
    adicionarFisio({ id: Date.now(), ...form });
    setForm({ nome: "", registro: "", telefone: "" });
    alert("Fisioterapeuta cadastrado");
    nav("/");
  }

  return (
    <div style={styles.card}>
      <h2>Cadastro de Fisioterapeuta</h2>
      <form onSubmit={handleSubmit} style={styles.form}>
        <input name="nome" placeholder="Nome completo" value={form.nome} onChange={handleChange} style={styles.input} />
        <input name="registro" placeholder="Registro" value={form.registro} onChange={handleChange} style={styles.input} />
        <input name="Telefone" placeholder="Telefone" value={form.telefone} onChange={handleChange} style={styles.input} />
        <button type="submit" style={styles.btn}>Cadastrar</button>
      </form>
    </div>
  );
}

const styles = {
  app: { display: "flex", minHeight: "100vh", fontFamily: "Inter, system-ui, sans-serif" },
  sidebar: { width: 220, padding: 20, background: "#fff", borderRight: "1px solid #eee" },
  main: { flex: 1, display: "flex", flexDirection: "column" },
  header: { padding: 16, background: "#f7fafc", borderBottom: "1px solid #eee", fontWeight: 600 },
  container: { padding: 20 },
  card: { background: "#fff", padding: 16, borderRadius: 8, boxShadow: "0 1px 3px rgba(0,0,0,0.06)" },
  stat: { padding: 12, background: "#fff", borderRadius: 8, boxShadow: "0 1px 2px rgba(0,0,0,0.04)" },
  form: { display: "flex", gap: 8, flexWrap: "wrap", alignItems: "center" },
  input: { padding: 8, border: "1px solid #ddd", borderRadius: 6, minWidth: 180 },
  btn: { padding: "8px 12px", background: "#2563eb", color: "#fff", border: "none", borderRadius: 6, cursor: "pointer" },
  table: { width: "100%", borderCollapse: "collapse", marginTop: 12 },
  link: { color: "#2563eb", textDecoration: "none" }
};
'@
