<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SHIFT.AI - シフト表表示版</title>
    <script src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
    <script src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
    <style>
        body { margin: 0; font-family: sans-serif; background: #f1f5f9; }
        table { width: 100%; border-collapse: collapse; background: #fff; }
        th, td { border: 1px solid #ddd; padding: 8px; text-align: center; min-width: 40px; }
        th { background: #f8fafc; font-size: 10px; }
        .staff-name { position: sticky; left: 0; background: #fff; font-weight: bold; z-index: 5; }
    </style>
</head>
<body>
    <div id="root"></div>

    <script type="text/babel">
        const { useState, useEffect } = React;

        function App() {
            const [user, setUser] = useState(null);
            
            // ログイン画面
            if (!user) {
                return (
                    <div style={{ height: "100vh", display: "flex", alignItems: "center", justifyContent: "center" }}>
                        <div style={{ background: "#fff", padding: 30, borderRadius: 10, textAlign: "center", boxShadow: "0 4px 6px rgba(0,0,0,0.1)" }}>
                            <h2>SHIFT.AI ログイン</h2>
                            <button 
                                onClick={() => setUser({ name: "管理者", role: "admin" })}
                                style={{ padding: "10px 20px", background: "#2563eb", color: "#fff", border: "none", borderRadius: 5, cursor: "pointer" }}
                            >
                                入室する（テスト用ボタン）
                            </button>
                        </div>
                    </div>
                );
            }

            return <ShiftContainer />;
        }

        function ShiftContainer() {
            const [shifts, setShifts] = useState(() => {
                const saved = localStorage.getItem("my_shifts_v100");
                return saved ? JSON.parse(saved) : {};
            });

            useEffect(() => {
                localStorage.setItem("my_shifts_v100", JSON.stringify(shifts));
            }, [shifts]);

            const days = Array.from({ length: 30 }, (_, i) => i + 1);
            const staffList = ["店長", "山田", "鈴木", "佐藤"];

            const editShift = (name, day) => {
                const key = `${name}-${day}`;
                const time = prompt(`${name}さんの ${day}日のシフトを入力をしてください\n(例: 09:00-18:00)`, shifts[key] || "");
                if (time !== null) {
                    setShifts(prev => ({ ...prev, [key]: time }));
                }
            };

            return (
                <div style={{ padding: "20px" }}>
                    <div style={{ display: "flex", justifyContent: "space-between", marginBottom: "10px" }}>
                        <h3>2026年 4月 シフト表</h3>
                        <button onClick={() => window.location.reload()}>更新</button>
                    </div>
                    
                    <div style={{ overflowX: "auto", border: "1px solid #ccc" }}>
                        <table>
                            <thead>
                                <tr>
                                    <th className="staff-name">氏名</th>
                                    {days.map(d => <th key={d}>{d}</th>)}
                                </tr>
                            </thead>
                            <tbody>
                                {staffList.map(name => (
                                    <tr key={name}>
                                        <td className="staff-name">{name}</td>
                                        {days.map(d => (
                                            <td 
                                                key={d} 
                                                onClick={() => editShift(name, d)}
                                                style={{ cursor: "pointer", fontSize: "10px", height: "40px" }}
                                            >
                                                {shifts[`${name}-${d}`] ? (
                                                    <div style={{ background: "#dbeafe", padding: "2px", borderRadius: "3px" }}>
                                                        {shifts[`${name}-${d}`]}
                                                    </div>
                                                ) : "-"}
                                            </td>
                                        ))}
                                    </tr>
                                ))}
                            </tbody>
                        </table>
                    </div>
                    <p style={{ fontSize: "12px", color: "#666" }}>※名前の横の数字（日付）のマスをタップすると、時間を入力できます。</p>
                </div>
            );
        }

        const root = ReactDOM.createRoot(document.getElementById('root'));
        root.render(<App />);
    </script>
</body>
</html>
