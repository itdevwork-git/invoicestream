<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>InvoiceStream - Management System</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800;900&display=swap');
        
        body { font-family: 'Inter', sans-serif; }
        
        .animate-shake {
            animation: shake 0.5s cubic-bezier(.36,.07,.19,.97) both;
        }
        @keyframes shake {
            10%, 90% { transform: translate3d(-1px, 0, 0); }
            20%, 80% { transform: translate3d(2px, 0, 0); }
            30%, 50%, 70% { transform: translate3d(-4px, 0, 0); }
            40%, 60% { transform: translate3d(4px, 0, 0); }
        }

        .status-pill {
            font-size: 10px;
            font-weight: 800;
            text-transform: uppercase;
            letter-spacing: 0.05em;
            padding: 4px 8px;
            border-radius: 8px;
            background: #f1f5f9;
            cursor: pointer;
        }

        .modal-backdrop {
            background-color: rgba(15, 23, 42, 0.6);
            backdrop-filter: blur(4px);
        }

        /* Hide elements by default */
        #dashboard-view, #upload-modal, #login-error { display: none; }
    </style>
</head>
<body class="bg-slate-50 text-slate-900">

    <!-- LOGIN SECTION -->
    <div id="login-view" class="min-h-screen bg-slate-950 flex items-center justify-center p-4">
        <div class="max-w-md w-full bg-slate-900 rounded-3xl p-8 border border-slate-800 shadow-2xl">
            <div class="flex flex-col items-center mb-8">
                <div class="bg-indigo-600 p-4 rounded-2xl text-white mb-4 shadow-lg shadow-indigo-500/20">
                    <i class="fa-solid fa-file-invoice text-4xl"></i>
                </div>
                <h1 class="text-2xl font-black text-white tracking-tight">InvoiceStream</h1>
                <p class="text-slate-400 text-sm">Admin Access Required</p>
            </div>

            <form id="login-form" class="space-y-5">
                <div>
                    <label class="block text-[10px] font-bold text-slate-500 uppercase tracking-widest mb-2 ml-1">Username</label>
                    <input type="text" id="username" class="w-full bg-slate-800 border border-slate-700 rounded-xl px-4 py-3 text-white focus:ring-2 focus:ring-indigo-500 outline-none transition-all" placeholder="Enter username" required>
                </div>

                <div>
                    <label class="block text-[10px] font-bold text-slate-500 uppercase tracking-widest mb-2 ml-1">Password</label>
                    <input type="password" id="password" class="w-full bg-slate-800 border border-slate-700 rounded-xl px-4 py-3 text-white focus:ring-2 focus:ring-indigo-500 outline-none transition-all" placeholder="••••••••" required>
                </div>

                <div id="login-error" class="flex items-center gap-2 text-rose-400 text-sm font-medium bg-rose-500/10 p-3 rounded-xl border border-rose-500/20 animate-shake">
                    <i class="fa-solid fa-triangle-exclamation"></i>
                    <span>You must be lost</span>
                </div>

                <button type="submit" class="w-full bg-indigo-600 hover:bg-indigo-700 text-white font-bold py-3.5 rounded-xl transition-all shadow-lg shadow-indigo-500/20 active:scale-[0.98] flex items-center justify-center gap-2">
                    <i class="fa-solid fa-lock"></i>
                    Unlock Dashboard
                </button>
            </form>
            <p class="mt-8 text-center text-slate-600 text-xs">Authorized Personnel Only</p>
        </div>
    </div>

    <!-- DASHBOARD SECTION -->
    <div id="dashboard-view">
        <nav class="bg-white border-b border-slate-200 px-6 py-4 flex justify-between items-center sticky top-0 z-10">
            <div class="flex items-center gap-2">
                <div class="bg-indigo-600 p-2 rounded-lg text-white">
                    <i class="fa-solid fa-file-invoice"></i>
                </div>
                <h1 class="text-xl font-bold tracking-tight">InvoiceStream</h1>
            </div>

            <div class="flex items-center gap-4">
                <div class="flex items-center bg-slate-100 rounded-full p-1">
                    <button onclick="setRole('Admin')" id="role-admin-btn" class="px-4 py-1.5 rounded-full text-xs font-medium transition-all bg-white shadow-sm text-indigo-600">Admin</button>
                    <button onclick="setRole('Member')" id="role-member-btn" class="px-4 py-1.5 rounded-full text-xs font-medium transition-all text-slate-500">Member</button>
                </div>
                <button onclick="handleLogout()" class="p-2 text-slate-400 hover:text-rose-500 transition-colors" title="Logout">
                    <i class="fa-solid fa-right-from-bracket"></i>
                </button>
            </div>
        </nav>

        <main class="max-w-7xl mx-auto p-6">
            <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 mb-8">
                <div>
                    <h2 class="text-3xl font-extrabold text-slate-800">Financial Overview</h2>
                    <p class="text-slate-500" id="role-indicator">Logged in as Admin</p>
                </div>
                <button onclick="openModal()" class="bg-indigo-600 hover:bg-indigo-700 text-white px-5 py-2.5 rounded-xl font-semibold flex items-center gap-2 transition-all shadow-lg shadow-indigo-200">
                    <i class="fa-solid fa-plus"></i>
                    Add Invoice
                </button>
            </div>

            <!-- Stats Grid -->
            <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mb-10">
                <div class="p-6 rounded-2xl border bg-indigo-50 border-indigo-100 text-indigo-700 shadow-sm">
                    <p class="text-sm font-medium opacity-80 mb-1">Total Revenue</p>
                    <div class="flex items-baseline gap-1">
                        <span class="text-2xl font-black" id="stat-total">$0.00</span>
                    </div>
                </div>
                <div class="p-6 rounded-2xl border bg-amber-50 border-amber-100 text-amber-700 shadow-sm">
                    <p class="text-sm font-medium opacity-80 mb-1">Awaiting Payment</p>
                    <div class="flex items-baseline gap-1">
                        <span class="text-2xl font-black" id="stat-pending">$0.00</span>
                    </div>
                </div>
                <div class="p-6 rounded-2xl border bg-emerald-50 border-emerald-100 text-emerald-700 shadow-sm">
                    <p class="text-sm font-medium opacity-80 mb-1">Total Collected</p>
                    <div class="flex items-baseline gap-1">
                        <span class="text-2xl font-black" id="stat-collected">$0.00</span>
                    </div>
                </div>
            </div>

            <div class="bg-white p-4 rounded-2xl border border-slate-200 mb-8 flex items-center gap-3">
                <i class="fa-solid fa-magnifying-glass text-slate-400"></i>
                <input type="text" id="search-input" placeholder="Search by company or invoice number..." class="flex-1 bg-transparent border-none focus:ring-0 text-slate-700 outline-none">
            </div>

            <!-- Board -->
            <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
                <div class="space-y-4">
                    <div class="flex items-center justify-between px-2">
                        <div class="flex items-center gap-2"><i class="fa-solid fa-clock text-blue-500"></i><h3 class="font-bold text-slate-700">Sent</h3></div>
                        <span id="count-sent" class="bg-slate-200 text-slate-600 text-xs font-bold px-2 py-0.5 rounded-full">0</span>
                    </div>
                    <div id="col-sent" class="space-y-4"></div>
                </div>
                <div class="space-y-4">
                    <div class="flex items-center justify-between px-2">
                        <div class="flex items-center gap-2"><i class="fa-solid fa-hourglass-half text-amber-500"></i><h3 class="font-bold text-slate-700">Awaiting</h3></div>
                        <span id="count-pending" class="bg-slate-200 text-slate-600 text-xs font-bold px-2 py-0.5 rounded-full">0</span>
                    </div>
                    <div id="col-pending" class="space-y-4"></div>
                </div>
                <div class="space-y-4">
                    <div class="flex items-center justify-between px-2">
                        <div class="flex items-center gap-2"><i class="fa-solid fa-circle-check text-emerald-500"></i><h3 class="font-bold text-slate-700">Received</h3></div>
                        <span id="count-received" class="bg-slate-200 text-slate-600 text-xs font-bold px-2 py-0.5 rounded-full">0</span>
                    </div>
                    <div id="col-received" class="space-y-4"></div>
                </div>
            </div>
        </main>
    </div>

    <!-- UPLOAD MODAL -->
    <div id="upload-modal" class="fixed inset-0 modal-backdrop z-50 flex items-center justify-center p-4">
        <div class="bg-white rounded-3xl shadow-2xl max-w-lg w-full overflow-hidden border border-slate-200">
            <div class="p-6 border-b border-slate-100 flex justify-between items-center bg-slate-50">
                <h3 class="text-xl font-bold flex items-center gap-2">
                    <i class="fa-solid fa-file-circle-plus text-indigo-600"></i>
                    Upload New Invoice
                </h3>
                <button onclick="closeModal()" class="text-slate-400 hover:text-slate-600"><i class="fa-solid fa-xmark text-xl"></i></button>
            </div>
            
            <div class="p-8">
                <div id="upload-step-1">
                    <div class="border-2 border-dashed border-slate-200 rounded-2xl p-10 flex flex-col items-center justify-center transition-colors hover:border-indigo-400 group cursor-pointer relative">
                        <input type="file" id="pdf-input" accept=".pdf" class="absolute inset-0 opacity-0 cursor-pointer">
                        <div class="bg-indigo-50 p-4 rounded-full text-indigo-600 group-hover:scale-110 transition-transform mb-4">
                            <i class="fa-solid fa-file-pdf text-3xl"></i>
                        </div>
                        <p class="font-bold text-slate-700 text-center">Drop PDF invoice here</p>
                        <p class="text-slate-400 text-sm mt-1">Gemini AI will extract details automatically</p>
                    </div>
                </div>

                <div id="upload-step-loading" class="hidden py-12 flex flex-col items-center">
                    <i class="fa-solid fa-circle-notch fa-spin text-indigo-600 text-5xl mb-4"></i>
                    <p class="font-bold text-slate-800">Gemini AI is reading PDF...</p>
                </div>

                <div id="upload-step-2" class="hidden space-y-6">
                    <div class="grid grid-cols-2 gap-4 text-left">
                        <div class="space-y-1">
                            <label class="text-[10px] font-bold text-slate-400 uppercase ml-1 tracking-widest">Invoice #</label>
                            <input type="text" id="ext-number" class="w-full bg-slate-50 border border-slate-200 rounded-xl px-3 py-2 text-sm focus:ring-2 focus:ring-indigo-500 outline-none">
                        </div>
                        <div class="space-y-1">
                            <label class="text-[10px] font-bold text-slate-400 uppercase ml-1 tracking-widest">Company</label>
                            <input type="text" id="ext-company" class="w-full bg-slate-50 border border-slate-200 rounded-xl px-3 py-2 text-sm focus:ring-2 focus:ring-indigo-500 outline-none">
                        </div>
                        <div class="space-y-1">
                            <label class="text-[10px] font-bold text-slate-400 uppercase ml-1 tracking-widest">Amount ($)</label>
                            <input type="number" id="ext-amount" class="w-full bg-slate-50 border border-slate-200 rounded-xl px-3 py-2 text-sm focus:ring-2 focus:ring-indigo-500 outline-none">
                        </div>
                        <div class="space-y-1">
                            <label class="text-[10px] font-bold text-slate-400 uppercase ml-1 tracking-widest">Date</label>
                            <input type="date" id="ext-date" class="w-full bg-slate-50 border border-slate-200 rounded-xl px-3 py-2 text-sm focus:ring-2 focus:ring-indigo-500 outline-none">
                        </div>
                    </div>
                    <button onclick="confirmInvoice()" class="w-full bg-indigo-600 hover:bg-indigo-700 text-white py-3 rounded-xl font-bold shadow-lg shadow-indigo-100 transition-all active:scale-95">Confirm & Save</button>
                </div>
            </div>
        </div>
    </div>

    <script>
        // State
        let currentUserRole = 'Admin';
        let invoices = [
            { id: '1', number: 'INV-001', company: 'Acme Corp', amount: 1250.00, date: '2023-10-01', status: 'Received' },
            { id: '2', number: 'INV-002', company: 'Stark Industries', amount: 4500.50, date: '2023-10-15', status: 'Awaiting Payment' },
            { id: '3', number: 'INV-003', company: 'Wayne Enterprises', amount: 800.00, date: '2023-10-20', status: 'Sent' },
        ];
        const apiKey = ""; // API Key handled by runtime

        // Selectors
        const loginView = document.getElementById('login-view');
        const dashboardView = document.getElementById('dashboard-view');
        const loginForm = document.getElementById('login-form');
        const loginError = document.getElementById('login-error');
        const searchInput = document.getElementById('search-input');
        const uploadModal = document.getElementById('upload-modal');

        // --- AUTH LOGIC ---
        loginForm.addEventListener('submit', (e) => {
            e.preventDefault();
            const u = document.getElementById('username').value;
            const p = document.getElementById('password').value;

            if (u === 'InvoiceStream' && p === 'notadminthistime') {
                loginView.style.display = 'none';
                dashboardView.style.display = 'block';
                renderDashboard();
            } else {
                loginError.style.display = 'flex';
                setTimeout(() => loginError.style.display = 'none', 3000);
            }
        });

        function handleLogout() {
            loginView.style.display = 'flex';
            dashboardView.style.display = 'none';
            document.getElementById('username').value = '';
            document.getElementById('password').value = '';
        }

        function setRole(role) {
            currentUserRole = role;
            document.getElementById('role-indicator').innerText = `Logged in as ${role}`;
            document.getElementById('role-admin-btn').className = role === 'Admin' ? 'px-4 py-1.5 rounded-full text-xs font-medium transition-all bg-white shadow-sm text-indigo-600' : 'px-4 py-1.5 rounded-full text-xs font-medium transition-all text-slate-500';
            document.getElementById('role-member-btn').className = role === 'Member' ? 'px-4 py-1.5 rounded-full text-xs font-medium transition-all bg-white shadow-sm text-indigo-600' : 'px-4 py-1.5 rounded-full text-xs font-medium transition-all text-slate-500';
            renderDashboard();
        }

        // --- MODAL & AI LOGIC ---
        function openModal() { uploadModal.style.display = 'flex'; resetUploadModal(); }
        function closeModal() { uploadModal.style.display = 'none'; }
        
        function resetUploadModal() {
            document.getElementById('upload-step-1').style.display = 'block';
            document.getElementById('upload-step-loading').style.display = 'none';
            document.getElementById('upload-step-2').style.display = 'none';
        }

        document.getElementById('pdf-input').addEventListener('change', async (e) => {
            const file = e.target.files[0];
            if (!file) return;

            document.getElementById('upload-step-1').style.display = 'none';
            document.getElementById('upload-step-loading').style.display = 'flex';

            try {
                const reader = new FileReader();
                reader.readAsDataURL(file);
                reader.onload = async () => {
                    const base64 = reader.result.split(',')[1];
                    const extracted = await fetchGeminiExtraction(base64);
                    
                    document.getElementById('ext-number').value = extracted.number || 'N/A';
                    document.getElementById('ext-company').value = extracted.company || 'Unknown';
                    document.getElementById('ext-amount').value = extracted.amount || 0;
                    document.getElementById('ext-date').value = extracted.date || new Date().toISOString().split('T')[0];

                    document.getElementById('upload-step-loading').style.display = 'none';
                    document.getElementById('upload-step-2').style.display = 'block';
                };
            } catch (err) {
                console.error(err);
                alert("Failed to analyze PDF. Please try again.");
                resetUploadModal();
            }
        });

        async function fetchGeminiExtraction(base64) {
            const prompt = `Analyze this invoice PDF and extract the following details as a JSON object: { "number": "string", "company": "string", "amount": number, "date": "YYYY-MM-DD" } Only return the raw JSON object.`;
            
            // Simplified retry logic
            const response = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`, {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify({
                    contents: [{ parts: [{ text: prompt }, { inlineData: { mimeType: "application/pdf", data: base64 } }] }],
                    generationConfig: { responseMimeType: "application/json" }
                })
            });
            const data = await response.json();
            return JSON.parse(data.candidates[0].content.parts[0].text);
        }

        function confirmInvoice() {
            const newInv = {
                id: Date.now().toString(),
                number: document.getElementById('ext-number').value,
                company: document.getElementById('ext-company').value,
                amount: parseFloat(document.getElementById('ext-amount').value),
                date: document.getElementById('ext-date').value,
                status: 'Sent'
            };
            invoices.unshift(newInv);
            closeModal();
            renderDashboard();
        }

        // --- DASHBOARD RENDERING ---
        searchInput.addEventListener('input', renderDashboard);

        function renderDashboard() {
            const term = searchInput.value.toLowerCase();
            const filtered = invoices.filter(i => i.company.toLowerCase().includes(term) || i.number.toLowerCase().includes(term));
            
            // Clear cols
            ['col-sent', 'col-pending', 'col-received'].forEach(id => document.getElementById(id).innerHTML = '');

            let total = 0, pending = 0, collected = 0;
            let counts = { Sent: 0, 'Awaiting Payment': 0, Received: 0 };

            filtered.forEach(inv => {
                const card = createInvoiceCard(inv);
                const colId = inv.status === 'Sent' ? 'col-sent' : (inv.status === 'Received' ? 'col-received' : 'col-pending');
                document.getElementById(colId).appendChild(card);
                
                total += inv.amount;
                if (inv.status === 'Received') collected += inv.amount;
                else pending += inv.amount;
                counts[inv.status]++;
            });

            // Update stats
            document.getElementById('stat-total').innerText = `$${total.toLocaleString(undefined, {minimumFractionDigits: 2})}`;
            document.getElementById('stat-pending').innerText = `$${pending.toLocaleString(undefined, {minimumFractionDigits: 2})}`;
            document.getElementById('stat-collected').innerText = `$${collected.toLocaleString(undefined, {minimumFractionDigits: 2})}`;
            
            document.getElementById('count-sent').innerText = counts['Sent'];
            document.getElementById('count-pending').innerText = counts['Awaiting Payment'];
            document.getElementById('count-received').innerText = counts['Received'];
        }

        function createInvoiceCard(inv) {
            const div = document.createElement('div');
            div.className = "bg-white border border-slate-200 rounded-2xl p-5 shadow-sm hover:shadow-md transition-shadow group";
            
            const adminActions = currentUserRole === 'Admin' ? `
                <div class="flex gap-1">
                    <button onclick="deleteInvoice('${inv.id}')" class="p-1.5 text-slate-300 hover:text-red-500 hover:bg-red-50 rounded-lg transition-colors"><i class="fa-solid fa-trash-can"></i></button>
                    <button class="p-1.5 text-slate-300 hover:text-slate-500 hover:bg-slate-100 rounded-lg transition-colors"><i class="fa-solid fa-box-archive"></i></button>
                </div>
            ` : '';

            div.innerHTML = `
                <div class="flex justify-between items-start mb-4">
                    <div class="text-left">
                        <p class="text-xs font-bold text-slate-400 mb-1">${inv.number}</p>
                        <h4 class="font-bold text-slate-800 leading-tight">${inv.company}</h4>
                    </div>
                    ${adminActions}
                </div>
                <div class="flex items-end justify-between">
                    <div class="text-left">
                        <p class="text-xs text-slate-400">Amount</p>
                        <p class="text-lg font-black text-slate-900">$${inv.amount.toLocaleString(undefined, {minimumFractionDigits: 2})}</p>
                    </div>
                    <div class="text-right">
                        <p class="text-[10px] text-slate-400 mb-1">Due ${inv.date}</p>
                        <select onchange="updateStatus('${inv.id}', this.value)" class="status-pill border-none outline-none">
                            <option value="Sent" ${inv.status === 'Sent' ? 'selected' : ''}>Sent</option>
                            <option value="Awaiting Payment" ${inv.status === 'Awaiting Payment' ? 'selected' : ''}>Awaiting</option>
                            <option value="Received" ${inv.status === 'Received' ? 'selected' : ''}>Received</option>
                        </select>
                    </div>
                </div>
            `;
            return div;
        }

        function deleteInvoice(id) {
            invoices = invoices.filter(i => i.id !== id);
            renderDashboard();
        }

        function updateStatus(id, status) {
            const idx = invoices.findIndex(i => i.id === id);
            invoices[idx].status = status;
            renderDashboard();
        }

    </script>
</body>
</html>