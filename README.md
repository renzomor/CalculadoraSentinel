# CalculadoraSentinel
Calculadora de uso interno
import { useState, useCallback } from "react";

const TIERS = {
  starter: {
    name: "Starter",
    monthly: 5500,
    setup: 8800,
    infraCost: 760,
    color: "#2DD4BF",
    colorDark: "#0D4F49",
    icon: "◈",
    maxStores: 10,
    desc: "Hasta 10 tiendas",
    features: ["Hard Stoppers básicos", "Soporte estándar", "Dashboard básico"],
    badge: null,
  },
  business: {
    name: "Business",
    monthly: 10500,
    setup: 18000,
    infraCost: 1900,
    color: "#6366F1",
    colorDark: "#1E1B4B",
    icon: "◆",
    maxStores: 50,
    desc: "Hasta 50 tiendas",
    features: ["Hard & Soft Stoppers", "Soporte prioritario", "Analytics avanzado"],
    badge: "MÁS POPULAR",
  },
  enterprise: {
    name: "Enterprise",
    monthly: 22000,
    setup: 40000,
    infraCost: 4750,
    color: "#F59E0B",
    colorDark: "#451A03",
    icon: "★",
    maxStores: 999,
    desc: "Ilimitado",
    features: ["Suite completa", "SLA dedicado", "Integraciones custom"],
    badge: null,
  },
};

const DEV_COST_MONTHLY = 4000;

function formatPEN(val) {
  return `S/. ${val.toLocaleString("es-PE", { minimumFractionDigits: 0, maximumFractionDigits: 0 })}`;
}

function formatPercent(val) {
  return `${val.toFixed(1)}%`;
}

function CircleProgress({ value, max = 100, color, size = 88 }) {
  const radius = (size - 10) / 2;
  const circ = 2 * Math.PI * radius;
  const clamped = Math.max(0, Math.min(value, max));
  const offset = circ - (clamped / max) * circ;
  const healthColor = value >= 40 ? "#2DD4BF" : value >= 20 ? "#F59E0B" : "#F87171";

  return (
    <svg width={size} height={size} style={{ transform: "rotate(-90deg)" }}>
      <circle cx={size / 2} cy={size / 2} r={radius} fill="none" stroke="#1E1E2E" strokeWidth={8} />
      <circle
        cx={size / 2} cy={size / 2} r={radius} fill="none"
        stroke={healthColor} strokeWidth={8}
        strokeDasharray={circ} strokeDashoffset={offset}
        strokeLinecap="round"
        style={{ transition: "stroke-dashoffset 0.6s cubic-bezier(0.4,0,0.2,1), stroke 0.3s" }}
      />
    </svg>
  );
}

function BarChart({ items, color }) {
  const max = Math.max(...items.map(i => Math.abs(i.value)), 1);
  return (
    <div style={{ display: "flex", flexDirection: "column", gap: 8 }}>
      {items.map((item, i) => {
        const pct = Math.abs(item.value) / max * 100;
        const isNeg = item.value < 0;
        return (
          <div key={i} style={{ display: "flex", alignItems: "center", gap: 8 }}>
            <div style={{ width: 130, fontSize: 11, color: "#6B6B80", textAlign: "right", flexShrink: 0 }}>
              {item.label}
            </div>
            <div style={{ flex: 1, height: 8, background: "#1A1A28", borderRadius: 4, overflow: "hidden" }}>
              <div style={{
                width: `${pct}%`, height: "100%",
                background: isNeg ? "#F87171" : (i === 0 ? color : "#34D399"),
                borderRadius: 4,
                transition: "width 0.5s cubic-bezier(0.4,0,0.2,1)",
              }} />
            </div>
            <div style={{
              width: 100, fontSize: 12, fontFamily: "'Space Mono', monospace",
              color: isNeg ? "#F87171" : "#E8E8ED", textAlign: "right", flexShrink: 0,
            }}>
              {isNeg ? "- " : ""}{formatPEN(Math.abs(item.value))}
            </div>
          </div>
        );
      })}
    </div>
  );
}

export default function PricingCalculator() {
  const [tier, setTier] = useState("business");
  const [clients, setClients] = useState(5);
  const [months, setMonths] = useState(12);
  const [hoveredTier, setHoveredTier] = useState(null);

  const t = TIERS[tier];

  const totalSetup = t.setup * clients;
  const mrr = t.monthly * clients;
  const arr = mrr * 12;
  const totalRevenue = mrr * months + totalSetup;
  const totalInfraCost = t.infraCost * clients * months;
  const totalDevCost = DEV_COST_MONTHLY * months * 3;
  const totalCost = totalInfraCost + totalDevCost;
  const grossProfit = totalRevenue - totalCost;
  const grossMargin = totalRevenue > 0 ? (grossProfit / totalRevenue) * 100 : 0;
  const monthlyMargin = mrr > 0 ? ((mrr - t.infraCost * clients - DEV_COST_MONTHLY * 3) / mrr) * 100 : 0;
  const arpu = clients > 0 ? mrr / clients : 0;
  const ltv = arpu * months;

  const plItems = [
    { label: "Ingresos recurrentes", value: mrr * months },
    { label: "Setup fees", value: totalSetup },
    { label: "Costo infraestructura", value: -totalInfraCost },
    { label: "Costo equipo dev", value: -totalDevCost },
  ];

  return (
    <div style={{
      minHeight: "100vh",
      background: "#07070F",
      fontFamily: "'DM Sans', 'Helvetica Neue', sans-serif",
      color: "#E8E8ED",
    }}>
      <style>{`
        @import url('https://fonts.googleapis.com/css2?family=DM+Sans:ital,opsz,wght@0,9..40,300;0,9..40,400;0,9..40,500;0,9..40,600;0,9..40,700;1,9..40,400&family=Space+Mono:wght@400;700&display=swap');
        *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

        body { background: #07070F; }

        input[type=range] {
          -webkit-appearance: none; appearance: none;
          width: 100%; height: 5px; border-radius: 10px;
          outline: none; cursor: pointer;
          background: linear-gradient(to right, ${t.color} 0%, ${t.color} ${((clients - 1) / 29) * 100}%, #1E1E30 ${((clients - 1) / 29) * 100}%, #1E1E30 100%);
        }
        input[type=range].months-range {
          background: linear-gradient(to right, ${t.color} 0%, ${t.color} ${((months - 3) / 33) * 100}%, #1E1E30 ${((months - 3) / 33) * 100}%, #1E1E30 100%);
        }
        input[type=range]::-webkit-slider-thumb {
          -webkit-appearance: none; appearance: none;
          width: 20px; height: 20px; border-radius: 50%;
          background: ${t.color};
          border: 3px solid #07070F;
          box-shadow: 0 0 0 2px ${t.color}55, 0 0 16px ${t.color}66;
          cursor: pointer;
          transition: box-shadow 0.2s, transform 0.15s;
        }
        input[type=range]::-webkit-slider-thumb:hover {
          transform: scale(1.25);
          box-shadow: 0 0 0 3px ${t.color}44, 0 0 24px ${t.color}88;
        }
        input[type=range]::-moz-range-thumb {
          width: 20px; height: 20px; border-radius: 50%;
          background: ${t.color}; border: 3px solid #07070F;
          box-shadow: 0 0 16px ${t.color}66; cursor: pointer;
        }

        .tier-card {
          transition: transform 0.25s cubic-bezier(0.4,0,0.2,1), box-shadow 0.25s, border-color 0.2s;
          cursor: pointer;
        }
        .tier-card:hover { transform: translateY(-4px); }

        .metric-card {
          transition: transform 0.2s cubic-bezier(0.4,0,0.2,1), border-color 0.2s;
        }
        .metric-card:hover { transform: translateY(-3px); }

        @keyframes fadeUp {
          from { opacity: 0; transform: translateY(14px); }
          to   { opacity: 1; transform: translateY(0); }
        }
        .fade-up { animation: fadeUp 0.45s ease-out both; }

        @keyframes pulse-glow {
          0%, 100% { opacity: 0.6; }
          50%       { opacity: 1; }
        }

        .badge-popular {
          animation: pulse-glow 2.5s ease-in-out infinite;
        }

        ::-webkit-scrollbar { width: 6px; }
        ::-webkit-scrollbar-track { background: #0D0D1A; }
        ::-webkit-scrollbar-thumb { background: #2A2A40; border-radius: 3px; }
      `}</style>

      {/* ── BG GRID ── */}
      <div style={{
        position: "fixed", inset: 0, zIndex: 0,
        backgroundImage: `
          linear-gradient(rgba(255,255,255,0.015) 1px, transparent 1px),
          linear-gradient(90deg, rgba(255,255,255,0.015) 1px, transparent 1px)
        `,
        backgroundSize: "48px 48px",
        pointerEvents: "none",
      }} />
      {/* Color orb */}
      <div style={{
        position: "fixed", top: "-20%", right: "-10%", width: 600, height: 600,
        borderRadius: "50%",
        background: `radial-gradient(circle, ${t.color}18 0%, transparent 70%)`,
        pointerEvents: "none", zIndex: 0,
        transition: "background 0.6s",
      }} />
      <div style={{
        position: "fixed", bottom: "-15%", left: "-5%", width: 500, height: 500,
        borderRadius: "50%",
        background: `radial-gradient(circle, #6366F118 0%, transparent 70%)`,
        pointerEvents: "none", zIndex: 0,
      }} />

      <div style={{ position: "relative", zIndex: 1, maxWidth: 1100, margin: "0 auto", padding: "40px 24px 60px" }}>

        {/* ── HEADER ── */}
        <div className="fade-up" style={{ textAlign: "center", marginBottom: 48 }}>
          <div style={{
            display: "inline-flex", alignItems: "center", gap: 8,
            background: `linear-gradient(135deg, ${t.color}22, ${t.color}0A)`,
            border: `1px solid ${t.color}40`,
            borderRadius: 100, padding: "6px 18px 6px 10px",
            marginBottom: 20,
          }}>
            <div style={{
              width: 24, height: 24, borderRadius: "50%",
              background: `${t.color}30`, border: `1px solid ${t.color}50`,
              display: "flex", alignItems: "center", justifyContent: "center",
              fontSize: 11, color: t.color,
            }}>◉</div>
            <span style={{ fontSize: 12, fontWeight: 600, color: t.color, letterSpacing: 2, textTransform: "uppercase" }}>
              Shield Sentinel · ISeg Perú
            </span>
          </div>

          <h1 style={{
            fontFamily: "'Space Mono', monospace",
            fontSize: "clamp(26px, 4vw, 42px)",
            fontWeight: 700,
            letterSpacing: -1,
            lineHeight: 1.15,
            background: `linear-gradient(135deg, #FFFFFF 30%, ${t.color})`,
            WebkitBackgroundClip: "text",
            WebkitTextFillColor: "transparent",
            backgroundClip: "text",
            marginBottom: 10,
            transition: "background 0.4s",
          }}>
            Calculadora de Pricing
          </h1>
          <p style={{ color: "#5A5A75", fontSize: 14, fontWeight: 400, maxWidth: 400, margin: "0 auto" }}>
            Proyección comercial por cliente · Modelo cost-plus + value-based
          </p>
        </div>

        {/* ── TIER SELECTOR ── */}
        <div className="fade-up" style={{
          display: "grid",
          gridTemplateColumns: "repeat(3, 1fr)",
          gap: 14,
          marginBottom: 32,
        }}>
          {Object.entries(TIERS).map(([key, val], idx) => {
            const isActive = tier === key;
            const isHovered = hoveredTier === key;
            return (
              <div
                key={key}
                className="tier-card"
                onClick={() => setTier(key)}
                onMouseEnter={() => setHoveredTier(key)}
                onMouseLeave={() => setHoveredTier(null)}
                style={{
                  position: "relative",
                  background: isActive
                    ? `linear-gradient(155deg, ${val.color}18 0%, ${val.color}06 60%, #0D0D1A 100%)`
                    : "#0D0D1A",
                  border: `1.5px solid ${isActive ? val.color : isHovered ? val.color + "50" : "#1A1A2E"}`,
                  borderRadius: 18,
                  padding: "22px 20px",
                  overflow: "hidden",
                  boxShadow: isActive ? `0 8px 32px ${val.color}18, inset 0 1px 0 ${val.color}20` : "none",
                }}
              >
                {/* Top glow bar */}
                {isActive && (
                  <div style={{
                    position: "absolute", top: 0, left: "10%", right: "10%", height: 2,
                    background: `linear-gradient(90deg, transparent, ${val.color}, transparent)`,
                    borderRadius: "0 0 4px 4px",
                  }} />
                )}

                {/* Popular badge */}
                {val.badge && (
                  <div className="badge-popular" style={{
                    position: "absolute", top: 14, right: 14,
                    background: `linear-gradient(135deg, ${val.color}, ${val.color}CC)`,
                    color: "#07070F", fontSize: 9, fontWeight: 700,
                    letterSpacing: 1.2, padding: "3px 8px", borderRadius: 100,
                  }}>
                    {val.badge}
                  </div>
                )}

                {/* Icon + Name */}
                <div style={{ display: "flex", alignItems: "center", gap: 10, marginBottom: 12 }}>
                  <div style={{
                    width: 36, height: 36, borderRadius: 10,
                    background: `${val.color}20`,
                    border: `1px solid ${val.color}35`,
                    display: "flex", alignItems: "center", justifyContent: "center",
                    fontSize: 16, color: val.color,
                    flexShrink: 0,
                  }}>
                    {val.icon}
                  </div>
                  <div>
                    <div style={{
                      fontFamily: "'Space Mono', monospace",
                      fontWeight: 700, fontSize: 14,
                      color: isActive ? val.color : "#5A5A78",
                      transition: "color 0.2s",
                    }}>{val.name}</div>
                    <div style={{ fontSize: 10, color: "#3A3A52" }}>{val.desc}</div>
                  </div>
                </div>

                {/* Price */}
                <div style={{
                  fontFamily: "'Space Mono', monospace",
                  fontSize: 20, fontWeight: 700,
                  color: isActive ? "#E8E8ED" : "#3A3A52",
                  marginBottom: 12,
                  transition: "color 0.2s",
                }}>
                  {formatPEN(val.monthly)}
                  <span style={{ fontSize: 11, fontWeight: 400, color: "#4A4A62" }}>/cli/mes</span>
                </div>

                {/* Features */}
                <div style={{ display: "flex", flexDirection: "column", gap: 5 }}>
                  {val.features.map((f, i) => (
                    <div key={i} style={{ display: "flex", alignItems: "center", gap: 6 }}>
                      <div style={{
                        width: 14, height: 14, borderRadius: "50%",
                        background: isActive ? `${val.color}25` : "#1A1A2E",
                        border: `1px solid ${isActive ? val.color + "50" : "#2A2A40"}`,
                        display: "flex", alignItems: "center", justifyContent: "center",
                        fontSize: 8, color: isActive ? val.color : "#3A3A52", flexShrink: 0,
                      }}>✓</div>
                      <span style={{ fontSize: 11, color: isActive ? "#8888A0" : "#3A3A52" }}>{f}</span>
                    </div>
                  ))}
                </div>
              </div>
            );
          })}
        </div>

        {/* ── MAIN CONTENT: 2-COL LAYOUT ── */}
        <div style={{
          display: "grid",
          gridTemplateColumns: "340px 1fr",
          gap: 20,
          alignItems: "start",
        }}>

          {/* ── LEFT COLUMN: CONTROLS ── */}
          <div style={{ display: "flex", flexDirection: "column", gap: 16 }}>

            {/* Sliders Card */}
            <div className="fade-up" style={{
              background: "#0D0D1A",
              border: "1px solid #1A1A2E",
              borderRadius: 18,
              padding: "24px",
            }}>
              <div style={{ fontSize: 12, color: t.color, fontWeight: 600, letterSpacing: 1.5, textTransform: "uppercase", marginBottom: 22 }}>
                Parámetros
              </div>

              {/* Clients Slider */}
              <div style={{ marginBottom: 28 }}>
                <div style={{ display: "flex", justifyContent: "space-between", alignItems: "baseline", marginBottom: 14 }}>
                  <label style={{ fontSize: 13, color: "#8888A0", fontWeight: 500 }}>Número de clientes</label>
                  <div style={{
                    fontFamily: "'Space Mono', monospace", fontSize: 26, fontWeight: 700,
                    color: t.color, lineHeight: 1,
                    textShadow: `0 0 20px ${t.color}66`,
                    transition: "color 0.3s, text-shadow 0.3s",
                  }}>
                    {clients}
                  </div>
                </div>
                <input
                  type="range" min={1} max={30} value={clients}
                  onChange={(e) => setClients(+e.target.value)}
                />
                <div style={{ display: "flex", justifyContent: "space-between", fontSize: 10, color: "#33334A", marginTop: 6 }}>
                  <span>1 cliente</span><span>30 clientes</span>
                </div>
              </div>

              {/* Months Slider */}
              <div>
                <div style={{ display: "flex", justifyContent: "space-between", alignItems: "baseline", marginBottom: 14 }}>
                  <label style={{ fontSize: 13, color: "#8888A0", fontWeight: 500 }}>Período de contrato</label>
                  <div style={{
                    fontFamily: "'Space Mono', monospace", fontSize: 26, fontWeight: 700,
                    color: t.color, lineHeight: 1,
                    textShadow: `0 0 20px ${t.color}66`,
                    transition: "color 0.3s, text-shadow 0.3s",
                  }}>
                    {months}<span style={{ fontSize: 14, fontWeight: 400, color: "#5A5A75" }}>m</span>
                  </div>
                </div>
                <input
                  className="months-range"
                  type="range" min={3} max={36} step={3} value={months}
                  onChange={(e) => setMonths(+e.target.value)}
                />
                <div style={{ display: "flex", justifyContent: "space-between", fontSize: 10, color: "#33334A", marginTop: 6 }}>
                  <span>3 meses</span><span>36 meses</span>
                </div>
              </div>
            </div>

            {/* ARPU + LTV mini stats */}
            <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 12 }}>
              {[
                { label: "ARPU", value: formatPEN(arpu), sub: "por cliente/mes", accent: "#818CF8" },
                { label: "LTV", value: formatPEN(ltv), sub: `en ${months} meses`, accent: "#34D399" },
              ].map((m, i) => (
                <div key={i} className="metric-card" style={{
                  background: "#0D0D1A",
                  border: "1px solid #1A1A2E",
                  borderRadius: 14,
                  padding: "16px",
                }}>
                  <div style={{ fontSize: 10, color: "#5A5A75", textTransform: "uppercase", letterSpacing: 1.5, marginBottom: 6 }}>{m.label}</div>
                  <div style={{
                    fontFamily: "'Space Mono', monospace", fontSize: 16, fontWeight: 700,
                    color: m.accent, marginBottom: 4,
                  }}>{m.value}</div>
                  <div style={{ fontSize: 10, color: "#33334A" }}>{m.sub}</div>
                </div>
              ))}
            </div>

            {/* Margin Circles */}
            <div className="fade-up" style={{
              background: "#0D0D1A",
              border: "1px solid #1A1A2E",
              borderRadius: 18,
              padding: "22px 20px",
            }}>
              <div style={{ fontSize: 12, color: t.color, fontWeight: 600, letterSpacing: 1.5, textTransform: "uppercase", marginBottom: 20 }}>
                Márgenes
              </div>
              <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 12 }}>
                {[
                  { label: "Margen Bruto Total", value: grossMargin },
                  { label: "Margen Mensual Op.", value: monthlyMargin },
                ].map((mg, i) => {
                  const healthColor = mg.value >= 40 ? "#2DD4BF" : mg.value >= 20 ? "#F59E0B" : "#F87171";
                  return (
                    <div key={i} style={{ textAlign: "center" }}>
                      <div style={{ position: "relative", display: "inline-block", marginBottom: 8 }}>
                        <CircleProgress value={mg.value} color={healthColor} size={88} />
                        <div style={{
                          position: "absolute", inset: 0,
                          display: "flex", alignItems: "center", justifyContent: "center",
                          flexDirection: "column",
                        }}>
                          <div style={{
                            fontFamily: "'Space Mono', monospace",
                            fontSize: 15, fontWeight: 700,
                            color: healthColor,
                          }}>{formatPercent(mg.value)}</div>
                        </div>
                      </div>
                      <div style={{ fontSize: 11, color: "#5A5A75", lineHeight: 1.3 }}>{mg.label}</div>
                    </div>
                  );
                })}
              </div>
            </div>

          </div>

          {/* ── RIGHT COLUMN: METRICS ── */}
          <div style={{ display: "flex", flexDirection: "column", gap: 16 }}>

            {/* MRR / ARR / Setup cards */}
            <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr 1fr", gap: 12 }}>
              {[
                { label: "MRR", value: formatPEN(mrr), sub: "Ingreso mensual recurrente", accent: t.color, glow: true },
                { label: "ARR", value: formatPEN(arr), sub: "Ingreso anual recurrente", accent: t.color, glow: false },
                { label: "Setup Total", value: formatPEN(totalSetup), sub: `${clients} × ${formatPEN(t.setup)}`, accent: "#34D399", glow: false },
              ].map((m, i) => (
                <div key={i} className="metric-card" style={{
                  background: m.glow ? `linear-gradient(145deg, ${t.color}18, #0D0D1A)` : "#0D0D1A",
                  border: `1px solid ${m.glow ? t.color + "30" : "#1A1A2E"}`,
                  borderRadius: 16, padding: "20px 18px",
                  position: "relative", overflow: "hidden",
                  boxShadow: m.glow ? `0 4px 24px ${t.color}12` : "none",
                }}>
                  {m.glow && (
                    <div style={{
                      position: "absolute", top: 0, left: "15%", right: "15%", height: 1,
                      background: `linear-gradient(90deg, transparent, ${t.color}60, transparent)`,
                    }} />
                  )}
                  <div style={{ fontSize: 10, color: "#5A5A75", textTransform: "uppercase", letterSpacing: 1.5, marginBottom: 8 }}>
                    {m.label}
                  </div>
                  <div style={{
                    fontFamily: "'Space Mono', monospace", fontSize: 18, fontWeight: 700,
                    color: m.accent, marginBottom: 6,
                    transition: "color 0.3s",
                  }}>{m.value}</div>
                  <div style={{ fontSize: 11, color: "#33334A" }}>{m.sub}</div>
                </div>
              ))}
            </div>

            {/* P&L Summary */}
            <div style={{
              background: `linear-gradient(155deg, ${t.color}10 0%, #0D0D1A 50%)`,
              border: `1px solid ${t.color}25`,
              borderRadius: 18,
              padding: "24px",
              position: "relative", overflow: "hidden",
            }}>
              <div style={{
                position: "absolute", top: 0, left: 0, right: 0, bottom: 0,
                background: `radial-gradient(ellipse at top left, ${t.color}08, transparent 60%)`,
                pointerEvents: "none",
              }} />
              <div style={{
                display: "flex", justifyContent: "space-between", alignItems: "center", marginBottom: 20,
              }}>
                <div>
                  <div style={{ fontSize: 12, color: t.color, fontWeight: 600, letterSpacing: 1.5, textTransform: "uppercase" }}>
                    P&L Proyectado
                  </div>
                  <div style={{ fontSize: 11, color: "#3A3A52", marginTop: 2 }}>{months} meses · {clients} cliente(s)</div>
                </div>
                <div style={{ textAlign: "right" }}>
                  <div style={{ fontSize: 10, color: "#5A5A75", textTransform: "uppercase", letterSpacing: 1 }}>Utilidad bruta</div>
                  <div style={{
                    fontFamily: "'Space Mono', monospace", fontSize: 22, fontWeight: 700,
                    color: grossProfit >= 0 ? "#2DD4BF" : "#F87171",
                    margintop: 2,
                  }}>{formatPEN(grossProfit)}</div>
                </div>
              </div>

              {/* Divider */}
              <div style={{ height: 1, background: `linear-gradient(90deg, ${t.color}30, transparent)`, marginBottom: 20 }} />

              {/* P&L Rows */}
              <div style={{ display: "flex", flexDirection: "column", gap: 4, marginBottom: 20 }}>
                {[
                  { label: "Ingresos totales", value: formatPEN(totalRevenue), color: "#E8E8ED", bold: true },
                  { label: `↳ Recurrente (${months}m)`, value: formatPEN(mrr * months), color: "#5A5A75", indent: true },
                  { label: "↳ Setup fees", value: formatPEN(totalSetup), color: "#5A5A75", indent: true },
                  null,
                  { label: "Costo infraestructura", value: `– ${formatPEN(totalInfraCost)}`, color: "#F87171" },
                  { label: "Costo equipo dev (×3)", value: `– ${formatPEN(totalDevCost)}`, color: "#F87171" },
                  null,
                  { label: "Utilidad bruta", value: formatPEN(grossProfit), color: grossProfit >= 0 ? "#2DD4BF" : "#F87171", bold: true },
                ].map((row, i) =>
                  row === null ? (
                    <div key={i} style={{ height: 1, background: "#1A1A2E", margin: "6px 0" }} />
                  ) : (
                    <div key={i} style={{
                      display: "flex", justifyContent: "space-between", alignItems: "center",
                      padding: "5px 0",
                      paddingLeft: row.indent ? 16 : 0,
                    }}>
                      <span style={{
                        fontSize: 12, color: row.bold ? "#8888A0" : row.indent ? "#3A3A52" : "#5A5A75",
                        fontWeight: row.bold ? 600 : 400,
                      }}>{row.label}</span>
                      <span style={{
                        fontFamily: "'Space Mono', monospace",
                        fontSize: row.bold ? 16 : 13,
                        fontWeight: row.bold ? 700 : 400,
                        color: row.color,
                      }}>{row.value}</span>
                    </div>
                  )
                )}
              </div>

              {/* Bar Chart */}
              <div style={{ height: 1, background: "#1A1A2E", marginBottom: 16 }} />
              <div style={{ fontSize: 11, color: "#3A3A52", textTransform: "uppercase", letterSpacing: 1, marginBottom: 10 }}>
                Composición visual
              </div>
              <BarChart items={plItems} color={t.color} />
            </div>

            {/* Total Revenue Highlight */}
            <div style={{
              background: "#0D0D1A",
              border: "1px solid #1A1A2E",
              borderRadius: 16,
              padding: "18px 22px",
              display: "flex",
              alignItems: "center",
              justifyContent: "space-between",
              flexWrap: "wrap",
              gap: 12,
            }}>
              {[
                { label: "Ingresos totales", value: formatPEN(totalRevenue), color: "#E8E8ED" },
                { label: "Costo total", value: formatPEN(totalCost), color: "#F87171" },
                { label: t.name + " · Setup", value: formatPEN(t.setup) + " /cli", color: "#818CF8" },
              ].map((s, i) => (
                <div key={i} style={{ textAlign: "center" }}>
                  <div style={{ fontSize: 10, color: "#3A3A52", textTransform: "uppercase", letterSpacing: 1, marginBottom: 4 }}>{s.label}</div>
                  <div style={{
                    fontFamily: "'Space Mono', monospace", fontSize: 15, fontWeight: 700, color: s.color,
                  }}>{s.value}</div>
                </div>
              ))}
            </div>

          </div>
        </div>

        {/* ── FOOTER ── */}
        <div style={{
          textAlign: "center", marginTop: 44,
          paddingTop: 20,
          borderTop: "1px solid #1A1A2E",
          display: "flex", alignItems: "center", justifyContent: "center", gap: 10,
          flexWrap: "wrap",
        }}>
          <div style={{
            width: 20, height: 20, borderRadius: "50%",
            background: `${t.color}20`, border: `1px solid ${t.color}40`,
            display: "flex", alignItems: "center", justifyContent: "center",
            fontSize: 9, color: t.color,
          }}>◉</div>
          <span style={{ fontSize: 11, color: "#2A2A40" }}>
            Shield Sentinel © ISeg Perú · Pricing v3 · Cost-plus (÷0.60) + Value-based (~20% client value capture)
          </span>
        </div>

      </div>
    </div>
  );
}
