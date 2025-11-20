<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CarbonPro - Karbon Yönetim Platformu</title>
    <script src="https://unpkg.com/react@18/umd/react.development.js"></script>
    <script src="https://unpkg.com/react-dom@18/umd/react-dom.development.js"></script>
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        :root {
            --primary-color: #10b981;
            --primary-dark: #059669;
            --secondary-color: #3b82f6;
            --danger-color: #dc2626;
            --warning-color: #f59e0b;
            --text-primary: #1e293b;
            --text-secondary: #64748b;
            --bg-primary: #ffffff;
            --bg-secondary: #f8fafc;
            --bg-tertiary: #f1f5f9;
            --border-color: #e5e7eb;
            --shadow: 0 4px 20px rgba(0,0,0,0.08);
            --radius: 12px;
        }
        
        [data-theme="dark"] {
            --text-primary: #f1f5f9;
            --text-secondary: #94a3b8;
            --bg-primary: #1e293b;
            --bg-secondary: #0f172a;
            --bg-tertiary: #334155;
            --border-color: #475569;
            --shadow: 0 4px 20px rgba(0,0,0,0.3);
        }
        
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: var(--bg-secondary);
            color: var(--text-primary);
            transition: all 0.3s ease;
        }
        
        .app-container {
            min-height: 100vh;
        }
        
        /* Giriş Sayfası */
        .login-container {
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            padding: 20px;
        }
        
        .login-card {
            background: var(--bg-primary);
            padding: 40px;
            border-radius: var(--radius);
            box-shadow: var(--shadow);
            width: 100%;
            max-width: 400px;
        }
        
        .login-tabs {
            display: flex;
            margin-bottom: 30px;
            border-bottom: 2px solid var(--border-color);
        }
        
        .login-tab {
            flex: 1;
            padding: 15px;
            text-align: center;
            background: none;
            border: none;
            color: var(--text-secondary);
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
        }
        
        .login-tab.active {
            color: var(--primary-color);
            border-bottom: 3px solid var(--primary-color);
        }
        
        /* Ana Uygulama */
        .navbar {
            background: var(--bg-primary);
            padding: 15px 30px;
            box-shadow: var(--shadow);
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .nav-brand {
            font-size: 1.5em;
            font-weight: bold;
            color: var(--primary-color);
        }
        
        .nav-controls {
            display: flex;
            align-items: center;
            gap: 15px;
        }
        
        .user-info {
            display: flex;
            align-items: center;
            gap: 10px;
            color: var(--text-primary);
        }
        
        .user-avatar {
            width: 35px;
            height: 35px;
            border-radius: 50%;
            background: var(--primary-color);
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-weight: bold;
        }
        
        .settings-btn, .logout-btn, .admin-btn {
            background: var(--bg-tertiary);
            border: none;
            padding: 8px 16px;
            border-radius: var(--radius);
            color: var(--text-primary);
            cursor: pointer;
            transition: all 0.3s ease;
            font-size: 14px;
            font-weight: 600;
        }
        
        .settings-btn:hover {
            background: var(--primary-color);
            color: white;
            transform: translateY(-1px);
        }
        
        .admin-btn {
            background: #8b5cf6;
            color: white;
        }
        
        .admin-btn:hover {
            background: #7c3aed;
            transform: translateY(-1px);
        }
        
        .logout-btn {
            background: var(--bg-tertiary);
            color: var(--text-primary);
        }
        
        .logout-btn:hover {
            background: #dc2626;
            color: white;
            transform: translateY(-1px);
        }
        
        /* Logout Modal */
        .modal-overlay {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: rgba(0, 0, 0, 0.5);
            display: flex;
            align-items: center;
            justify-content: center;
            z-index: 1000;
        }
        
        .modal-content {
            background: var(--bg-primary);
            padding: 30px;
            border-radius: 20px;
            box-shadow: var(--shadow);
            max-width: 400px;
            width: 90%;
            text-align: center;
        }
        
        .modal-title {
            font-size: 1.3em;
            font-weight: bold;
            margin-bottom: 20px;
            color: var(--text-primary);
        }
        
        .modal-buttons {
            display: flex;
            gap: 15px;
            margin-top: 25px;
        }
        
        .modal-btn {
            flex: 1;
            padding: 12px 20px;
            border: none;
            border-radius: 10px;
            font-size: 16px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
        }
        
        .modal-btn.confirm {
            background: #dc2626;
            color: white;
        }
        
        .modal-btn.confirm:hover {
            background: #b91c1c;
            transform: translateY(-1px);
        }
        
        .modal-btn.cancel {
            background: var(--bg-tertiary);
            color: var(--text-primary);
        }
        
        .modal-btn.cancel:hover {
            background: var(--border-color);
            transform: translateY(-1px);
        }
        
        .content-area {
            padding: 30px;
            max-width: 1200px;
            margin: 0 auto;
        }
        
        /* Dashboard Grid */
        .dashboard {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 20px;
            margin-bottom: 30px;
        }
        
        .metric-card {
            background: var(--bg-primary);
            padding: 25px;
            border-radius: var(--radius);
            box-shadow: var(--shadow);
            text-align: center;
            border-left: 4px solid var(--primary-color);
        }
        
        .metric-card.today {
            border-left-color: #10b981;
        }
        
        .metric-card.month {
            border-left-color: #3b82f6;
        }
        
        .metric-card.year {
            border-left-color: #8b5cf6;
        }
        
        .metric-card.total {
            border-left-color: #f59e0b;
        }
        
        .metric-card.average {
            border-left-color: #ef4444;
        }
        
        .metric-card.count {
            border-left-color: #06b6d4;
        }
        
        .metric-value {
            font-size: 1.8em;
            font-weight: bold;
            color: var(--text-primary);
            margin: 10px 0;
        }
        
        .metric-label {
            color: var(--text-secondary);
            font-weight: 600;
            font-size: 14px;
        }
        
        .metric-subtitle {
            color: var(--text-secondary);
            font-size: 12px;
            margin-top: 5px;
        }
        
        /* Form ve Tablo */
        .form-section {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
            background: var(--bg-primary);
            padding: 30px;
            border-radius: var(--radius);
            box-shadow: var(--shadow);
            margin-bottom: 30px;
        }
        
        .form-group {
            display: flex;
            flex-direction: column;
            gap: 8px;
        }
        
        label {
            font-weight: 600;
            color: var(--text-primary);
            font-size: 14px;
        }
        
        select, input {
            padding: 12px;
            border: 2px solid var(--border-color);
            border-radius: 8px;
            font-size: 16px;
            background: var(--bg-primary);
            color: var(--text-primary);
            transition: all 0.3s ease;
        }
        
        select:focus, input:focus {
            outline: none;
            border-color: var(--primary-color);
        }
        
        .button-group {
            grid-column: 1 / -1;
            display: flex;
            gap: 15px;
            margin-top: 20px;
        }
        
        button {
            padding: 12px 20px;
            border: none;
            border-radius: 8px;
            font-size: 16px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
        }
        
        .primary-btn {
            background: var(--primary-color);
            color: white;
            flex: 1;
        }
        
        .secondary-btn {
            background: var(--bg-tertiary);
            color: var(--text-primary);
            flex: 1;
        }
        
        .danger-btn {
            background: var(--danger-color);
            color: white;
        }
        
        .warning-btn {
            background: var(--warning-color);
            color: white;
        }
        
        button:hover:not(:disabled) {
            transform: translateY(-1px);
            box-shadow: var(--shadow);
        }
        
        button:disabled {
            opacity: 0.6;
            cursor: not-allowed;
        }
        
        .table-section {
            margin-bottom: 40px;
        }
        
        .table-container {
            background: var(--bg-primary);
            border-radius: var(--radius);
            overflow: hidden;
            box-shadow: var(--shadow);
        }
        
        table {
            width: 100%;
            border-collapse: collapse;
        }
        
        th {
            background: var(--bg-tertiary);
            padding: 15px;
            text-align: left;
            font-weight: 600;
            color: var(--text-primary);
            border-bottom: 2px solid var(--border-color);
        }
        
        td {
            padding: 15px;
            border-bottom: 1px solid var(--border-color);
            color: var(--text-primary);
        }
        
        .notification {
            padding: 12px;
            margin-bottom: 20px;
            border-radius: 8px;
            font-weight: 600;
        }
        
        .error {
            background: #fef2f2;
            color: var(--danger-color);
            border-left: 4px solid var(--danger-color);
        }
        
        .success {
            background: #f0fdf4;
            color: var(--primary-dark);
            border-left: 4px solid var(--primary-dark);
        }
        
        .settings-section {
            background: var(--bg-primary);
            padding: 30px;
            border-radius: var(--radius);
            box-shadow: var(--shadow);
        }
        
        .settings-group {
            margin-bottom: 25px;
        }
        
        .settings-title {
            font-size: 1.2em;
            font-weight: 600;
            margin-bottom: 15px;
            color: var(--text-primary);
        }
        
        .theme-options, .language-options {
            display: flex;
            gap: 15px;
        }
        
        .theme-option, .language-option {
            flex: 1;
            padding: 15px;
            border: 2px solid var(--border-color);
            border-radius: var(--radius);
            text-align: center;
            cursor: pointer;
            transition: all 0.3s ease;
        }
        
        .theme-option.active, .language-option.active {
            border-color: var(--primary-color);
            background: var(--bg-secondary);
        }
        
        .period-comparison {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 15px;
            margin-top: 20px;
        }
        
        .period-card {
            background: var(--bg-tertiary);
            padding: 15px;
            border-radius: var(--radius);
            text-align: center;
        }
        
        .period-value {
            font-size: 1.4em;
            font-weight: bold;
            color: var(--text-primary);
            margin: 5px 0;
        }
        
        .period-label {
            color: var(--text-secondary);
            font-size: 12px;
        }

        /* Admin Panel */
        .admin-panel {
            background: var(--bg-primary);
            padding: 30px;
            border-radius: var(--radius);
            box-shadow: var(--shadow);
            margin-bottom: 30px;
        }

        .admin-stats {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 15px;
            margin-bottom: 25px;
        }

        .admin-stat-card {
            background: var(--bg-tertiary);
            padding: 20px;
            border-radius: var(--radius);
            text-align: center;
        }

        .admin-stat-value {
            font-size: 1.5em;
            font-weight: bold;
            color: var(--primary-color);
            margin: 5px 0;
        }

        .admin-stat-label {
            color: var(--text-secondary);
            font-size: 12px;
        }

        .users-table {
            margin-top: 20px;
        }

        .status-indicator {
            display: inline-block;
            width: 10px;
            height: 10px;
            border-radius: 50%;
            margin-right: 8px;
        }

        .status-active {
            background: var(--primary-color);
        }

        .status-inactive {
            background: var(--text-secondary);
        }

        .admin-actions {
            display: flex;
            gap: 10px;
            margin-bottom: 20px;
        }

        /* Loading Spinner */
        .loading-spinner {
            display: inline-block;
            width: 20px;
            height: 20px;
            border: 3px solid #f3f3f3;
            border-top: 3px solid var(--primary-color);
            border-radius: 50%;
            animation: spin 1s linear infinite;
            margin-right: 10px;
        }

        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }

        .test-accounts {
            margin-top: 20px;
            padding: 15px;
            background: var(--bg-tertiary);
            border-radius: var(--radius);
            font-size: 12px;
            color: var(--text-secondary);
        }

        .test-accounts h4 {
            margin-bottom: 8px;
            color: var(--text-primary);
        }

        .test-account {
            display: flex;
            justify-content: space-between;
            margin-bottom: 4px;
        }

        .account-info {
            background: var(--bg-tertiary);
            padding: 15px;
            border-radius: var(--radius);
            margin-bottom: 15px;
        }

        .account-info-item {
            display: flex;
            justify-content: space-between;
            margin-bottom: 8px;
        }

        .account-info-label {
            font-weight: 600;
            color: var(--text-secondary);
        }

        .account-info-value {
            color: var(--text-primary);
        }
    </style>
</head>
<body>
    <div id="root"></div>

    <script type="text/babel">
        const { useState, useEffect } = React;

        // KUSURSUZ BACKEND SERVICE - Tüm özelliklerle birlikte
        class CarbonBackendService {
            constructor() {
                this.isOnline = true;
                this.users = this.initializeUsers();
            }

            initializeUsers() {
                const storedUsers = localStorage.getItem('carbonUsers');
                if (storedUsers) {
                    return JSON.parse(storedUsers);
                }

                // Varsayılan kullanıcılar - Sadece demo hesaplar
                const defaultUsers = [
                    {
                        id: 1,
                        email: 'admin@carbonpro.com',
                        password: 'admin123',
                        companyName: 'CarbonPro Admin',
                        role: 'admin',
                        status: 'active',
                        createdAt: new Date().toISOString(),
                        lastLogin: new Date().toISOString()
                    },
                    {
                        id: 2,
                        email: 'demo@carbonpro.com',
                        password: 'demo123',
                        companyName: 'Demo Şirket',
                        role: 'user',
                        status: 'active',
                        createdAt: new Date().toISOString(),
                        lastLogin: new Date().toISOString()
                    }
                ];

                localStorage.setItem('carbonUsers', JSON.stringify(defaultUsers));
                return defaultUsers;
            }

            async request(endpoint, options = {}) {
                // Kısa ve sabit delay
                await new Promise(resolve => setTimeout(resolve, 300));
                
                try {
                    const mockData = await this.getMockData(endpoint, options);
                    return {
                        success: true,
                        data: mockData,
                        message: 'İşlem başarılı'
                    };
                } catch (error) {
                    console.error('Backend Error:', error);
                    return {
                        success: false,
                        message: error.message || 'Backend hatası'
                    };
                }
            }

            async getMockData(endpoint, options) {
                const now = new Date();
                
                switch(endpoint) {
                    case '/auth/login':
                        const { email, password } = JSON.parse(options.body);
                        
                        // Gerçek kullanıcı doğrulama
                        const user = this.users.find(u => u.email === email && u.password === password);
                        
                        if (!user) {
                            throw new Error('Geçersiz email veya şifre');
                        }

                        // Son giriş tarihini güncelle
                        user.lastLogin = now.toISOString();
                        localStorage.setItem('carbonUsers', JSON.stringify(this.users));

                        // Şifreyi response'tan çıkar
                        const { password: _, ...userWithoutPassword } = user;

                        return {
                            user: userWithoutPassword,
                            token: 'mock_jwt_token_' + Date.now(),
                            expiresIn: 3600
                        };

                    case '/auth/register':
                        const registerData = JSON.parse(options.body);
                        
                        // Email kontrolü
                        const existingUser = this.users.find(u => u.email === registerData.email);
                        if (existingUser) {
                            throw new Error('Bu email adresi zaten kullanılıyor');
                        }

                        // Yeni kullanıcı oluştur
                        const newUser = {
                            id: Date.now(),
                            email: registerData.email,
                            password: registerData.password,
                            companyName: registerData.companyName || 'Yeni Şirket',
                            role: 'user',
                            status: 'active',
                            createdAt: now.toISOString(),
                            lastLogin: now.toISOString()
                        };

                        this.users.push(newUser);
                        localStorage.setItem('carbonUsers', JSON.stringify(this.users));

                        // Şifreyi response'tan çıkar
                        const { password: __, ...newUserWithoutPassword } = newUser;

                        return {
                            user: newUserWithoutPassword,
                            token: 'mock_jwt_token_' + Date.now(),
                            expiresIn: 3600
                        };

                    case '/emissions':
                        if (options.method === 'POST') {
                            const emissionData = JSON.parse(options.body);
                            return {
                                id: Date.now(),
                                ...emissionData,
                                createdAt: now.toISOString(),
                                updatedAt: now.toISOString()
                            };
                        } else {
                            return JSON.parse(localStorage.getItem('carbonRecords') || '[]');
                        }

                    case '/emissions/stats':
                        const records = JSON.parse(localStorage.getItem('carbonRecords') || '[]');
                        const today = new Date(now.getFullYear(), now.getMonth(), now.getDate());
                        const currentMonth = new Date(now.getFullYear(), now.getMonth(), 1);
                        const currentYear = new Date(now.getFullYear(), 0, 1);

                        let todayEmission = 0;
                        let monthEmission = 0;
                        let yearEmission = 0;
                        let totalEmission = 0;

                        records.forEach(record => {
                            const recordDate = new Date(record.timestamp);
                            const emission = record.emission || 0;
                            
                            totalEmission += emission;
                            if (recordDate >= today) todayEmission += emission;
                            if (recordDate >= currentMonth) monthEmission += emission;
                            if (recordDate >= currentYear) yearEmission += emission;
                        });

                        return {
                            total: totalEmission,
                            today: todayEmission,
                            month: monthEmission,
                            year: yearEmission,
                            average: records.length > 0 ? totalEmission / records.length : 0,
                            count: records.length
                        };

                    case '/admin/dashboard':
                        return {
                            totalUsers: this.users.length,
                            activeUsers: this.users.filter(u => u.status === 'active').length,
                            totalEmissions: 28765.42,
                            monthlyGrowth: 12.8,
                            systemHealth: 'mükemmel',
                            serverStatus: 'çevrimiçi',
                            databaseSize: '3.2 GB'
                        };

                    case '/admin/users':
                        // Şifreleri gizle
                        return this.users.map(user => {
                            const { password, ...userWithoutPassword } = user;
                            return userWithoutPassword;
                        });

                    default:
                        return { endpoint: endpoint, timestamp: now.toISOString() };
                }
            }

            async login(email, password) {
                const response = await this.request('/auth/login', {
                    method: 'POST',
                    body: JSON.stringify({ email, password })
                });
                
                if (response.success) {
                    localStorage.setItem('carbonAuthToken', response.data.token);
                    localStorage.setItem('carbonUser', JSON.stringify(response.data.user));
                }
                
                return response;
            }

            async register(email, password, companyName) {
                const response = await this.request('/auth/register', {
                    method: 'POST',
                    body: JSON.stringify({ email, password, companyName })
                });

                if (response.success) {
                    localStorage.setItem('carbonAuthToken', response.data.token);
                    localStorage.setItem('carbonUser', JSON.stringify(response.data.user));
                }

                return response;
            }

            async verifyToken() {
                const user = JSON.parse(localStorage.getItem('carbonUser') || 'null');
                if (user) {
                    return { success: true, data: { user } };
                }
                return { success: false };
            }

            async createEmission(emissionData) {
                const response = await this.request('/emissions', {
                    method: 'POST',
                    body: JSON.stringify(emissionData)
                });

                if (response.success) {
                    const records = JSON.parse(localStorage.getItem('carbonRecords') || '[]');
                    records.unshift(response.data);
                    localStorage.setItem('carbonRecords', JSON.stringify(records));
                }

                return response;
            }

            async getEmissions() {
                return await this.request('/emissions');
            }

            async getEmissionStats() {
                return await this.request('/emissions/stats');
            }

            async getAdminDashboard() {
                return await this.request('/admin/dashboard');
            }

            async getUsersList() {
                return await this.request('/admin/users');
            }

            // Rapor oluşturma fonksiyonu
            generateReport(records, currentUser, language) {
                const reportData = {
                    company: currentUser.companyName,
                    totalRecords: records.length,
                    totalEmission: records.reduce((sum, record) => sum + record.emission, 0).toFixed(2),
                    todayEmission: records.filter(r => {
                        const recordDate = new Date(r.timestamp);
                        const today = new Date();
                        return recordDate.toDateString() === today.toDateString();
                    }).reduce((sum, r) => sum + r.emission, 0).toFixed(2),
                    generatedAt: new Date().toLocaleString(language === 'tr' ? 'tr-TR' : 'en-US')
                };

                const reportText = language === 'tr' ? `
CARBONPRO KARBON EMİSYON RAPORU
================================

Şirket: ${reportData.company}
Rapor Tarihi: ${reportData.generatedAt}

GENEL İSTATİSTİKLER:
--------------------
Toplam Kayıt Sayısı: ${reportData.totalRecords}
Toplam Emisyon: ${reportData.totalEmission} kg CO₂e
Bugünkü Emisyon: ${reportData.todayEmission} kg CO₂e

DETAYLI KAYITLAR:
-----------------
${records.map(record => `
Tarih: ${new Date(record.timestamp).toLocaleString('tr-TR')}
Aktivite: ${record.activity}
Detay: ${record.subActivity}
Miktar: ${record.amount}
Emisyon: ${record.emission} kg CO₂e
${'-'.repeat(40)}
`).join('')}

Özet: ${currentUser.companyName} şirketi toplam ${reportData.totalEmission} kg CO₂e emisyon üretmiştir.

CarbonPro - Sürdürülebilir Gelecek İçin
                ` : `
CARBONPRO CARBON EMISSION REPORT
================================

Company: ${reportData.company}
Report Date: ${reportData.generatedAt}

GENERAL STATISTICS:
-------------------
Total Records: ${reportData.totalRecords}
Total Emission: ${reportData.totalEmission} kg CO₂e
Today's Emission: ${reportData.todayEmission} kg CO₂e

DETAILED RECORDS:
-----------------
${records.map(record => `
Date: ${new Date(record.timestamp).toLocaleString('en-US')}
Activity: ${record.activity}
Detail: ${record.subActivity}
Amount: ${record.amount}
Emission: ${record.emission} kg CO₂e
${'-'.repeat(40)}
`).join('')}

Summary: ${currentUser.companyName} company has produced total ${reportData.totalEmission} kg CO₂e emissions.

CarbonPro - For a Sustainable Future
                `;

                return reportText;
            }
        }

        const translations = {
            tr: {
                appName: "CarbonPro",
                login: "Giriş Yap",
                register: "Kayıt Ol",
                logout: "Çıkış",
                settings: "Ayarlar",
                calculate: "Hesapla",
                generateReport: "Rapor Oluştur",
                clear: "Temizle",
                today: "Bugün",
                thisMonth: "Bu Ay",
                thisYear: "Bu Yıl",
                total: "Toplam",
                average: "Ortalama",
                records: "Kayıtlar",
                email: "E-posta",
                password: "Şifre",
                companyName: "Şirket Adı",
                loginSuccess: "Giriş başarılı!",
                calculating: "Hesaplanıyor...",
                todayEmission: "Bugünün Emisyonu",
                monthEmission: "Bu Ayın Emisyonu", 
                yearEmission: "Bu Yılın Emisyonu",
                totalEmission: "Toplam Emisyon",
                averageEmission: "Ortalama Emisyon",
                recordCount: "Kayıt Sayısı",
                adminPanel: "Yönetici Paneli",
                systemOverview: "Sistem Genel Bakış",
                totalUsers: "Toplam Kullanıcı",
                activeUsers: "Aktif Kullanıcı",
                userManagement: "Kullanıcı Yönetimi",
                userCompany: "Kullanıcı / Şirket",
                activityType: "Aktivite Tipi",
                detailType: "Detay Tipi",
                amount: "Miktar",
                select: "Seçiniz",
                other: "Diğer",
                calculated: "hesaplandı!",
                pleaseEnterValidInfo: "Lütfen geçerli bilgileri girin",
                errorOccurred: "Bir hata oluştu: ",
                calculationError: "Hesaplama hatası",
                errorDuringCalculation: "Hesaplama sırasında hata: ",
                logoutConfirmation: "HESABINIZDAN ÇIKIŞ YAPILACAKTIR ONAYLIYOR MUSUNUZ?",
                yes: "EVET",
                no: "HAYIR",
                back: "Geri Dön",
                theme: "Tema",
                lightTheme: "Açık Tema",
                darkTheme: "Koyu Tema",
                language: "Dil",
                adminWelcome: "Yönetici paneline hoş geldiniz!",
                backToDashboard: "← Dashboard'a Dön",
                dashboard: "Dashboard",
                user: "Kullanıcı",
                activity: "Aktivite",
                date: "Tarih",
                emission: "Emisyon",
                accountInfo: "Hesap Bilgileri",
                membershipDate: "Üyelik Tarihi",
                lastLogin: "Son Giriş",
                reportGenerated: "Rapor başarıyla oluşturuldu!",
                clearConfirm: "Tüm kayıtlar silinecek. Emin misiniz?",
                clearedSuccess: "Tüm kayıtlar temizlendi!",
                noRecordsError: "Rapor oluşturmak için kayıt bulunamadı"
            },
            en: {
                appName: "CarbonPro",
                login: "Login", 
                register: "Register",
                logout: "Logout",
                settings: "Settings",
                calculate: "Calculate",
                generateReport: "Generate Report",
                clear: "Clear",
                today: "Today",
                thisMonth: "This Month",
                thisYear: "This Year", 
                total: "Total",
                average: "Average",
                records: "Records",
                email: "Email",
                password: "Password",
                companyName: "Company Name",
                loginSuccess: "Login successful!",
                calculating: "Calculating...",
                todayEmission: "Today's Emission",
                monthEmission: "This Month's Emission",
                yearEmission: "This Year's Emission", 
                totalEmission: "Total Emission",
                averageEmission: "Average Emission",
                recordCount: "Record Count",
                adminPanel: "Admin Panel",
                systemOverview: "System Overview",
                totalUsers: "Total Users",
                activeUsers: "Active Users",
                userManagement: "User Management",
                userCompany: "User / Company",
                activityType: "Activity Type",
                detailType: "Detail Type",
                amount: "Amount",
                select: "Select",
                other: "Other",
                calculated: "calculated!",
                pleaseEnterValidInfo: "Please enter valid information",
                errorOccurred: "An error occurred: ",
                calculationError: "Calculation error",
                errorDuringCalculation: "Error during calculation: ",
                logoutConfirmation: "ARE YOU SURE YOU WANT TO LOG OUT?",
                yes: "YES",
                no: "NO",
                back: "Back",
                theme: "Theme",
                lightTheme: "Light Theme",
                darkTheme: "Dark Theme",
                language: "Language",
                adminWelcome: "Welcome to admin panel!",
                backToDashboard: "← Back to Dashboard",
                dashboard: "Dashboard",
                user: "User",
                activity: "Activity",
                date: "Date",
                emission: "Emission",
                accountInfo: "Account Information",
                membershipDate: "Membership Date",
                lastLogin: "Last Login",
                reportGenerated: "Report generated successfully!",
                clearConfirm: "All records will be deleted. Are you sure?",
                clearedSuccess: "All records cleared!",
                noRecordsError: "No records found to generate report"
            }
        };

        const EMISSION_FACTORS = {
            transport_km: { car: 0.21, bus: 0.08, train: 0.04, plane: 0.25, motorcycle: 0.12 },
            electricity_kwh: { average: 0.45, renewable: 0.02, coal: 0.95 },
            natural_gas_m3: 2.75
        };

        const ACTIVITY_OPTIONS = {
            transport_km: [
                { value: 'car', label: { tr: 'Otomobil', en: 'Car' } },
                { value: 'bus', label: { tr: 'Otobüs', en: 'Bus' } },
                { value: 'train', label: { tr: 'Tren', en: 'Train' } },
                { value: 'plane', label: { tr: 'Uçak', en: 'Plane' } },
                { value: 'motorcycle', label: { tr: 'Motosiklet', en: 'Motorcycle' } }
            ],
            electricity_kwh: [
                { value: 'average', label: { tr: 'Ortalama', en: 'Average' } },
                { value: 'renewable', label: { tr: 'Yenilenebilir', en: 'Renewable' } },
                { value: 'coal', label: { tr: 'Kömür', en: 'Coal' } }
            ],
            natural_gas_m3: [
                { value: 'natural_gas', label: { tr: 'Doğalgaz', en: 'Natural Gas' } }
            ]
        };

        function CarbonPlatform() {
            const [currentUser, setCurrentUser] = useState(null);
            const [isLogin, setIsLogin] = useState(true);
            const [selectedUser, setSelectedUser] = useState('');
            const [activity, setActivity] = useState('transport_km');
            const [subActivity, setSubActivity] = useState('car');
            const [amount, setAmount] = useState('');
            const [records, setRecords] = useState([]);
            const [error, setError] = useState(null);
            const [success, setSuccess] = useState(null);
            const [loading, setLoading] = useState(false);
            const [theme, setTheme] = useState(localStorage.getItem('carbonTheme') || 'light');
            const [language, setLanguage] = useState('tr');
            const [showSettings, setShowSettings] = useState(false);
            const [showLogoutModal, setShowLogoutModal] = useState(false);
            const [backendService] = useState(new CarbonBackendService());
            const [adminData, setAdminData] = useState(null);
            const [usersList, setUsersList] = useState([]);
            const [currentView, setCurrentView] = useState('dashboard');

            const [loginData, setLoginData] = useState({
                email: '',
                password: '',
                companyName: ''
            });

            const [emissionMetrics, setEmissionMetrics] = useState({
                total: 0, today: 0, month: 0, year: 0, average: 0, count: 0
            });

            const t = (key) => translations[language]?.[key] || translations.tr[key] || key;

            // Aktivite değiştiğinde alt aktiviteyi sıfırla
            useEffect(() => {
                const options = ACTIVITY_OPTIONS[activity];
                if (options && options.length > 0) {
                    setSubActivity(options[0].value);
                }
            }, [activity]);

            // Uygulama başlatma
            useEffect(() => {
                const initializeApp = async () => {
                    try {
                        const savedUser = localStorage.getItem('carbonUser');
                        if (savedUser) {
                            const user = JSON.parse(savedUser);
                            setCurrentUser(user);
                            
                            // Verileri yükle
                            const emissionsResponse = await backendService.getEmissions();
                            const statsResponse = await backendService.getEmissionStats();
                            
                            if (emissionsResponse.success) setRecords(emissionsResponse.data);
                            if (statsResponse.success) setEmissionMetrics(statsResponse.data);
                            
                            // Admin ise admin verilerini yükle
                            if (user.role === 'admin') {
                                const adminResponse = await backendService.getAdminDashboard();
                                const usersResponse = await backendService.getUsersList();
                                if (adminResponse.success) setAdminData(adminResponse.data);
                                if (usersResponse.success) setUsersList(usersResponse.data);
                            }
                        }
                    } catch (err) {
                        console.log('Uygulama başlatıldı');
                    }
                };

                initializeApp();
            }, []);

            // Tema değişikliği
            useEffect(() => {
                document.body.setAttribute('data-theme', theme);
                localStorage.setItem('carbonTheme', theme);
            }, [theme]);

            // Admin paneline geçişte verileri yenile
            useEffect(() => {
                if (currentView === 'admin' && currentUser?.role === 'admin') {
                    const loadAdminData = async () => {
                        const adminResponse = await backendService.getAdminDashboard();
                        const usersResponse = await backendService.getUsersList();
                        if (adminResponse.success) setAdminData(adminResponse.data);
                        if (usersResponse.success) setUsersList(usersResponse.data);
                    };
                    loadAdminData();
                }
            }, [currentView, currentUser]);

            // Giriş/Kayıt işlemi
            const handleAuth = async () => {
                try {
                    setError(null);
                    setLoading(true);

                    if (!loginData.email || !loginData.password) {
                        setError(t('email') + ' ve ' + t('password') + ' gereklidir');
                        return;
                    }

                    let response;
                    if (isLogin) {
                        response = await backendService.login(loginData.email, loginData.password);
                    } else {
                        if (!loginData.companyName) {
                            setError(t('companyName') + ' gereklidir');
                            return;
                        }
                        response = await backendService.register(loginData.email, loginData.password, loginData.companyName);
                    }

                    if (response.success) {
                        setCurrentUser(response.data.user);
                        setSuccess(t('loginSuccess'));
                        setLoginData({ email: '', password: '', companyName: '' });
                        
                        // Verileri yükle
                        const [emissionsRes, statsRes] = await Promise.all([
                            backendService.getEmissions(),
                            backendService.getEmissionStats()
                        ]);
                        
                        if (emissionsRes.success) setRecords(emissionsRes.data);
                        if (statsRes.success) setEmissionMetrics(statsRes.data);
                        
                        // Admin ise admin verilerini yükle
                        if (response.data.user.role === 'admin') {
                            const [adminRes, usersRes] = await Promise.all([
                                backendService.getAdminDashboard(),
                                backendService.getUsersList()
                            ]);
                            if (adminRes.success) setAdminData(adminRes.data);
                            if (usersRes.success) setUsersList(usersRes.data);
                        }
                    } else {
                        setError(response.message || 'Giriş başarısız');
                    }
                } catch (err) {
                    setError(t('errorOccurred') + err.message);
                } finally {
                    setLoading(false);
                }
            };

            // Emisyon hesaplama
            const calculateEmission = async () => {
                if (!currentUser) return;

                if (!selectedUser || !amount || amount <= 0) {
                    setError(t('pleaseEnterValidInfo'));
                    return;
                }

                setError(null);
                setLoading(true);

                try {
                    let emission = 0;
                    
                    switch(activity) {
                        case 'transport_km':
                            emission = parseFloat(amount) * (EMISSION_FACTORS.transport_km[subActivity] || 0.15);
                            break;
                        case 'electricity_kwh':
                            emission = parseFloat(amount) * (EMISSION_FACTORS.electricity_kwh[subActivity] || 0.45);
                            break;
                        case 'natural_gas_m3':
                            emission = parseFloat(amount) * EMISSION_FACTORS.natural_gas_m3;
                            break;
                        default:
                            emission = parseFloat(amount) * 0.15;
                    }

                    const emissionData = {
                        user: selectedUser,
                        activity,
                        subActivity,
                        amount: parseFloat(amount),
                        emission: parseFloat(emission.toFixed(2)),
                        timestamp: new Date().toISOString()
                    };

                    const response = await backendService.createEmission(emissionData);

                    if (response.success) {
                        setRecords(prev => [response.data, ...prev]);
                        setSuccess(emission.toFixed(2) + ' kg CO₂e ' + t('calculated'));
                        setAmount('');
                        
                        // İstatistikleri güncelle
                        const statsResponse = await backendService.getEmissionStats();
                        if (statsResponse.success) {
                            setEmissionMetrics(statsResponse.data);
                        }
                    } else {
                        setError(t('calculationError'));
                    }
                } catch (err) {
                    setError(t('errorDuringCalculation') + err.message);
                } finally {
                    setLoading(false);
                }
            };

            // Rapor oluşturma
            const generateReport = () => {
                if (records.length === 0) {
                    setError(t('noRecordsError'));
                    return;
                }

                const reportText = backendService.generateReport(records, currentUser, language);
                
                const blob = new Blob([reportText], { type: 'text/plain' });
                const url = URL.createObjectURL(blob);
                const link = document.createElement('a');
                link.href = url;
                link.download = `carbon-report-${currentUser.companyName}-${new Date().toISOString().split('T')[0]}.txt`;
                document.body.appendChild(link);
                link.click();
                document.body.removeChild(link);
                URL.revokeObjectURL(url);

                setSuccess(t('reportGenerated'));
            };

            // Kayıtları temizleme
            const clearAllRecords = () => {
                if (window.confirm(t('clearConfirm'))) {
                    setRecords([]);
                    localStorage.removeItem('carbonRecords');
                    setEmissionMetrics({
                        total: 0, today: 0, month: 0, year: 0, average: 0, count: 0
                    });
                    setSuccess(t('clearedSuccess'));
                }
            };

            const AdminPanel = () => (
                <div className="admin-panel">
                    <h2>{t('adminPanel')}</h2>
                    <div className="success notification">
                        ✅ {t('adminWelcome')}
                    </div>
                    
                    <div className="settings-group">
                        <div className="settings-title">{t('systemOverview')}</div>
                        <div className="admin-stats">
                            <div className="admin-stat-card">
                                <div className="admin-stat-label">{t('totalUsers')}</div>
                                <div className="admin-stat-value">{adminData?.totalUsers || 0}</div>
                            </div>
                            <div className="admin-stat-card">
                                <div className="admin-stat-label">{t('activeUsers')}</div>
                                <div className="admin-stat-value">{adminData?.activeUsers || 0}</div>
                            </div>
                            <div className="admin-stat-card">
                                <div className="admin-stat-label">Toplam Emisyon</div>
                                <div className="admin-stat-value">{adminData?.totalEmissions?.toFixed(2) || '0'}</div>
                            </div>
                        </div>
                    </div>

                    <div className="settings-group">
                        <div className="settings-title">{t('userManagement')}</div>
                        <div className="table-container users-table">
                            <table>
                                <thead>
                                    <tr>
                                        <th>ID</th>
                                        <th>E-posta</th>
                                        <th>Şirket</th>
                                        <th>Rol</th>
                                        <th>Durum</th>
                                        <th>Kayıt Tarihi</th>
                                        <th>Son Giriş</th>
                                    </tr>
                                </thead>
                                <tbody>
                                    {usersList.map(user => (
                                        <tr key={user.id}>
                                            <td>{user.id}</td>
                                            <td>{user.email}</td>
                                            <td>{user.companyName}</td>
                                            <td>
                                                <span style={{color: user.role === 'admin' ? '#8b5cf6' : 'inherit'}}>
                                                    {user.role === 'admin' ? 'Yönetici' : 'Kullanıcı'}
                                                </span>
                                            </td>
                                            <td>
                                                <span className={`status-indicator ${user.status === 'active' ? 'status-active' : 'status-inactive'}`}></span>
                                                {user.status === 'active' ? 'Aktif' : 'Pasif'}
                                            </td>
                                            <td>{new Date(user.createdAt).toLocaleDateString('tr-TR')}</td>
                                            <td>{user.lastLogin ? new Date(user.lastLogin).toLocaleDateString('tr-TR') : 'N/A'}</td>
                                        </tr>
                                    ))}
                                </tbody>
                            </table>
                        </div>
                    </div>

                    <button className="secondary-btn" onClick={() => setCurrentView('dashboard')}>
                        {t('backToDashboard')}
                    </button>
                </div>
            );

            // Test hesapları bileşeni - SADECE demo hesaplar gösteriliyor
            const TestAccountsInfo = () => (
                <div className="test-accounts">
                    <h4>Demo Hesaplar (Test için):</h4>
                    <div className="test-account">
                        <span>Admin:</span>
                        <span>admin@carbonpro.com / admin123</span>
                    </div>
                    <div className="test-account">
                        <span>Kullanıcı:</span>
                        <span>demo@carbonpro.com / demo123</span>
                    </div>
                </div>
            );

            if (!currentUser) {
                return (
                    <div className="app-container">
                        <div className="login-container">
                            <div className="login-card">
                                <h2 style={{textAlign: 'center', marginBottom: '30px', color: 'var(--text-primary)'}}>
                                    {t('appName')}
                                </h2>
                                
                                <div className="login-tabs">
                                    <button 
                                        className={`login-tab ${isLogin ? 'active' : ''}`}
                                        onClick={() => setIsLogin(true)}
                                    >
                                        {t('login')}
                                    </button>
                                    <button 
                                        className={`login-tab ${!isLogin ? 'active' : ''}`}
                                        onClick={() => setIsLogin(false)}
                                    >
                                        {t('register')}
                                    </button>
                                </div>

                                {error && <div className="notification error">{error}</div>}
                                {success && <div className="notification success">{success}</div>}

                                <div className="form-group">
                                    <label>{t('email')}:</label>
                                    <input 
                                        type="email" 
                                        value={loginData.email}
                                        onChange={e => setLoginData({...loginData, email: e.target.value})}
                                        placeholder="ornek@firma.com"
                                        disabled={loading}
                                    />
                                </div>

                                <div className="form-group">
                                    <label>{t('password')}:</label>
                                    <input 
                                        type="password" 
                                        value={loginData.password}
                                        onChange={e => setLoginData({...loginData, password: e.target.value})}
                                        placeholder="Şifreniz"
                                        disabled={loading}
                                    />
                                </div>

                                {!isLogin && (
                                    <div className="form-group">
                                        <label>{t('companyName')}:</label>
                                        <input 
                                            type="text" 
                                            value={loginData.companyName}
                                            onChange={e => setLoginData({...loginData, companyName: e.target.value})}
                                            placeholder="Şirket adınız"
                                            disabled={loading}
                                        />
                                    </div>
                                )}

                                <button 
                                    className="primary-btn" 
                                    onClick={handleAuth}
                                    style={{width: '100%', marginTop: '20px'}}
                                    disabled={loading}
                                >
                                    {loading && <span className="loading-spinner"></span>}
                                    {isLogin ? t('login') : t('register')}
                                </button>

                                <TestAccountsInfo />
                            </div>
                        </div>
                    </div>
                );
            }

            return (
                <div className="app-container">
                    {showLogoutModal && (
                        <div className="modal-overlay">
                            <div className="modal-content">
                                <div className="modal-title">
                                    {t('logoutConfirmation')}
                                </div>
                                <div className="modal-buttons">
                                    <button className="modal-btn cancel" onClick={() => setShowLogoutModal(false)}>
                                        {t('no')}
                                    </button>
                                    <button className="modal-btn confirm" onClick={() => {
                                        setCurrentUser(null);
                                        localStorage.removeItem('carbonUser');
                                        localStorage.removeItem('carbonAuthToken');
                                        setShowLogoutModal(false);
                                        setCurrentView('dashboard');
                                    }}>
                                        {t('yes')}
                                    </button>
                                </div>
                            </div>
                        </div>
                    )}

                    <nav className="navbar">
                        <div className="nav-brand">{t('appName')}</div>
                        <div className="nav-controls">
                            <div className="user-info">
                                <div className="user-avatar">
                                    {currentUser.companyName?.charAt(0)?.toUpperCase() || currentUser.email?.charAt(0)?.toUpperCase() || 'K'}
                                </div>
                                <span>{currentUser.companyName || currentUser.email}</span>
                                {currentUser.role === 'admin' && (
                                    <span style={{fontSize: '12px', color: '#8b5cf6', marginLeft: '5px'}}>
                                        (Yönetici)
                                    </span>
                                )}
                            </div>
                            
                            {currentUser.role === 'admin' && (
                                <button 
                                    className="admin-btn"
                                    onClick={() => setCurrentView(currentView === 'admin' ? 'dashboard' : 'admin')}
                                >
                                    {currentView === 'admin' ? t('dashboard') : t('adminPanel')}
                                </button>
                            )}
                            
                            <button 
                                className="settings-btn"
                                onClick={() => setShowSettings(!showSettings)}
                            >
                                {t('settings')}
                            </button>
                            <button className="logout-btn" onClick={() => setShowLogoutModal(true)}>
                                {t('logout')}
                            </button>
                        </div>
                    </nav>

                    <div className="content-area">
                        {error && <div className="notification error">{error}</div>}
                        {success && <div className="notification success">{success}</div>}

                        {showSettings ? (
                            <div className="settings-section">
                                <h2>{t('settings')}</h2>
                                
                                <div className="settings-group">
                                    <div className="settings-title">{t('accountInfo')}</div>
                                    <div className="account-info">
                                        <div className="account-info-item">
                                            <span className="account-info-label">{t('companyName')}:</span>
                                            <span className="account-info-value">{currentUser.companyName}</span>
                                        </div>
                                        <div className="account-info-item">
                                            <span className="account-info-label">{t('email')}:</span>
                                            <span className="account-info-value">{currentUser.email}</span>
                                        </div>
                                        <div className="account-info-item">
                                            <span className="account-info-label">{t('membershipDate')}:</span>
                                            <span className="account-info-value">
                                                {new Date(currentUser.createdAt).toLocaleDateString(language === 'tr' ? 'tr-TR' : 'en-US')}
                                            </span>
                                        </div>
                                        <div className="account-info-item">
                                            <span className="account-info-label">{t('lastLogin')}:</span>
                                            <span className="account-info-value">
                                                {currentUser.lastLogin ? new Date(currentUser.lastLogin).toLocaleDateString(language === 'tr' ? 'tr-TR' : 'en-US') : 'N/A'}
                                            </span>
                                        </div>
                                    </div>
                                </div>

                                <div className="settings-group">
                                    <div className="settings-title">{t('theme')}</div>
                                    <div className="theme-options">
                                        <div 
                                            className={`theme-option ${theme === 'light' ? 'active' : ''}`}
                                            onClick={() => setTheme('light')}
                                        >
                                            {t('lightTheme')}
                                        </div>
                                        <div 
                                            className={`theme-option ${theme === 'dark' ? 'active' : ''}`}
                                            onClick={() => setTheme('dark')}
                                        >
                                            {t('darkTheme')}
                                        </div>
                                    </div>
                                </div>

                                <div className="settings-group">
                                    <div className="settings-title">{t('language')}</div>
                                    <div className="language-options">
                                        <div 
                                            className={`language-option ${language === 'tr' ? 'active' : ''}`}
                                            onClick={() => setLanguage('tr')}
                                        >
                                            Türkçe
                                        </div>
                                        <div 
                                            className={`language-option ${language === 'en' ? 'active' : ''}`}
                                            onClick={() => setLanguage('en')}
                                        >
                                            English
                                        </div>
                                    </div>
                                </div>

                                <button className="secondary-btn" onClick={() => setShowSettings(false)}>
                                    {t('back')}
                                </button>
                            </div>
                        ) : currentView === 'admin' ? (
                            <AdminPanel />
                        ) : (
                            <>
                                <div className="dashboard">
                                    <div className="metric-card today">
                                        <div className="metric-label">{t('todayEmission')}</div>
                                        <div className="metric-value">{emissionMetrics.today.toFixed(2)} kg</div>
                                        <div className="metric-subtitle">CO₂e</div>
                                    </div>
                                    
                                    <div className="metric-card month">
                                        <div className="metric-label">{t('monthEmission')}</div>
                                        <div className="metric-value">{emissionMetrics.month.toFixed(2)} kg</div>
                                        <div className="metric-subtitle">CO₂e</div>
                                    </div>
                                    
                                    <div className="metric-card year">
                                        <div className="metric-label">{t('yearEmission')}</div>
                                        <div className="metric-value">{emissionMetrics.year.toFixed(2)} kg</div>
                                        <div className="metric-subtitle">CO₂e</div>
                                    </div>
                                    
                                    <div className="metric-card total">
                                        <div className="metric-label">{t('totalEmission')}</div>
                                        <div className="metric-value">{emissionMetrics.total.toFixed(2)} kg</div>
                                        <div className="metric-subtitle">CO₂e</div>
                                    </div>
                                    
                                    <div className="metric-card average">
                                        <div className="metric-label">{t('averageEmission')}</div>
                                        <div className="metric-value">{emissionMetrics.average.toFixed(2)} kg</div>
                                        <div className="metric-subtitle">kayıt başına</div>
                                    </div>
                                    
                                    <div className="metric-card count">
                                        <div className="metric-label">{t('recordCount')}</div>
                                        <div className="metric-value">{emissionMetrics.count}</div>
                                        <div className="metric-subtitle">toplam aktivite</div>
                                    </div>
                                </div>

                                <section className="form-section">
                                    <div className="form-group">
                                        <label>{t('userCompany')}:</label>
                                        <select 
                                            value={selectedUser} 
                                            onChange={e => setSelectedUser(e.target.value)}
                                        >
                                            <option value=''>{t('select')}</option>
                                            <option value={currentUser.companyName}>{currentUser.companyName}</option>
                                            <option value={t('other')}>{t('other')}</option>
                                        </select>
                                    </div>

                                    <div className="form-group">
                                        <label>{t('activityType')}:</label>
                                        <select 
                                            value={activity} 
                                            onChange={e => setActivity(e.target.value)}
                                        >
                                            <option value="transport_km">Ulaşım (km)</option>
                                            <option value="electricity_kwh">Elektrik (kWh)</option>
                                            <option value="natural_gas_m3">Doğalgaz (m³)</option>
                                        </select>
                                    </div>

                                    <div className="form-group">
                                        <label>{t('detailType')}:</label>
                                        <select 
                                            value={subActivity} 
                                            onChange={e => setSubActivity(e.target.value)}
                                        >
                                            {ACTIVITY_OPTIONS[activity]?.map(option => (
                                                <option key={option.value} value={option.value}>
                                                    {option.label[language]}
                                                </option>
                                            ))}
                                        </select>
                                    </div>

                                    <div className="form-group">
                                        <label>{t('amount')}:</label>
                                        <input 
                                            type="number" 
                                            placeholder="Örn: 100" 
                                            value={amount} 
                                            onChange={e => setAmount(e.target.value)}
                                            min="0"
                                            step="0.1"
                                        />
                                    </div>

                                    <div className="button-group">
                                        <button 
                                            className="primary-btn" 
                                            onClick={calculateEmission}
                                            disabled={loading}
                                        >
                                            {loading && <span className="loading-spinner"></span>}
                                            {t('calculate')}
                                        </button>
                                        <button className="secondary-btn" onClick={generateReport}>
                                            {t('generateReport')}
                                        </button>
                                        <button className="danger-btn" onClick={clearAllRecords}>
                                            {t('clear')}
                                        </button>
                                    </div>
                                </section>

                                <section className="table-section">
                                    <h2 style={{marginBottom: '20px', color: 'var(--text-primary)'}}>
                                        {t('records')} ({emissionMetrics.count} {t('records').toLowerCase()})
                                    </h2>
                                    <div className="table-container">
                                        <table>
                                            <thead>
                                                <tr>
                                                    <th>{t('user')}</th>
                                                    <th>{t('activity')}</th>
                                                    <th>{t('detail')}</th>
                                                    <th>{t('amount')}</th>
                                                    <th>{t('emission')} (kg CO₂e)</th>
                                                    <th>{t('date')}</th>
                                                </tr>
                                            </thead>
                                            <tbody>
                                                {records.map(r => (
                                                    <tr key={r.id}>
                                                        <td>{r.user}</td>
                                                        <td>{r.activity}</td>
                                                        <td>{r.subActivity}</td>
                                                        <td>{r.amount}</td>
                                                        <td><strong>{r.emission.toFixed(2)}</strong></td>
                                                        <td>{new Date(r.timestamp).toLocaleString('tr-TR')}</td>
                                                    </tr>
                                                ))}
                                                {records.length === 0 && (
                                                    <tr>
                                                        <td colSpan="6" style={{textAlign: 'center', padding: '40px', color: 'var(--text-secondary)'}}>
                                                            Henüz kayıt bulunmamaktadır.
                                                        </td>
                                                    </tr>
                                                )}
                                            </tbody>
                                        </table>
                                    </div>
                                </section>
                            </>
                        )}
                    </div>
                </div>
            );
        }

        ReactDOM.render(<CarbonPlatform />, document.getElementById('root'));
    </script>
</body>
</html>
