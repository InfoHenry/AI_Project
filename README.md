<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AI Financial Advisor - Smart Spending Analysis</title>
    <script src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
    <script src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.0/dist/chart.umd.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/PapaParse/5.4.1/papaparse.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
        }

        .container {
            max-width: 1400px;
            margin: 0 auto;
        }

        .header {
            text-align: center;
            color: white;
            margin-bottom: 40px;
        }

        .header h1 {
            font-size: 2.5rem;
            margin-bottom: 10px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.2);
        }

        .header p {
            font-size: 1.1rem;
            opacity: 0.9;
        }

        .card {
            background: white;
            border-radius: 16px;
            padding: 30px;
            margin-bottom: 24px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
        }

        .upload-section {
            text-align: center;
            padding: 40px 20px;
            border: 3px dashed #667eea;
            border-radius: 12px;
            background: #f8f9ff;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .upload-section:hover {
            background: #f0f2ff;
            border-color: #764ba2;
        }

        .upload-section.drag-over {
            background: #e8ebff;
            border-color: #667eea;
            transform: scale(1.02);
        }

        .upload-icon {
            font-size: 3rem;
            margin-bottom: 16px;
        }

        input[type="file"] {
            display: none;
        }

        .btn {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            border: none;
            padding: 12px 32px;
            border-radius: 8px;
            font-size: 1rem;
            font-weight: 600;
            cursor: pointer;
            transition: transform 0.2s ease, box-shadow 0.2s ease;
            margin-top: 12px;
        }

        .btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(102, 126, 234, 0.4);
        }

        .btn:disabled {
            opacity: 0.6;
            cursor: not-allowed;
            transform: none;
        }

        .btn-secondary {
            background: #6c757d;
            margin-left: 8px;
        }

        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
            margin-bottom: 24px;
        }

        .stat-card {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 24px;
            border-radius: 12px;
            text-align: center;
        }

        .stat-label {
            font-size: 0.9rem;
            opacity: 0.9;
            margin-bottom: 8px;
        }

        .stat-value {
            font-size: 2rem;
            font-weight: 700;
        }

        .chart-container {
            position: relative;
            height: 400px;
            margin: 20px 0;
        }

        .tabs {
            display: flex;
            gap: 8px;
            margin-bottom: 24px;
            border-bottom: 2px solid #e0e0e0;
        }

        .tab {
            padding: 12px 24px;
            background: none;
            border: none;
            color: #666;
            font-size: 1rem;
            font-weight: 600;
            cursor: pointer;
            border-bottom: 3px solid transparent;
            transition: all 0.3s ease;
        }

        .tab.active {
            color: #667eea;
            border-bottom-color: #667eea;
        }

        .loading {
            text-align: center;
            padding: 40px;
            color: #667eea;
        }

        .spinner {
            border: 4px solid #f3f3f3;
            border-top: 4px solid #667eea;
            border-radius: 50%;
            width: 50px;
            height: 50px;
            animation: spin 1s linear infinite;
            margin: 0 auto 20px;
        }

        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }

        .transactions-table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 20px;
        }

        .transactions-table th,
        .transactions-table td {
            padding: 12px;
            text-align: left;
            border-bottom: 1px solid #e0e0e0;
        }

        .transactions-table th {
            background: #f8f9ff;
            font-weight: 600;
            color: #667eea;
        }

        .transactions-table tr:hover {
            background: #f8f9ff;
        }

        .category-badge {
            display: inline-block;
            padding: 4px 12px;
            border-radius: 12px;
            font-size: 0.85rem;
            font-weight: 600;
        }

        .amount-positive {
            color: #10b981;
            font-weight: 600;
        }

        .amount-negative {
            color: #ef4444;
            font-weight: 600;
        }

        .prediction-card {
            background: linear-gradient(135deg, #fbbf24 0%, #f59e0b 100%);
            color: white;
            padding: 24px;
            border-radius: 12px;
            margin: 20px 0;
        }

        .recommendation-card {
            background: linear-gradient(135deg, #10b981 0%, #059669 100%);
            color: white;
            padding: 24px;
            border-radius: 12px;
            margin: 20px 0;
        }

        .insight-text {
            font-size: 1.1rem;
            line-height: 1.6;
            margin: 12px 0;
        }

        .goal-input-section {
            background: #f8f9ff;
            padding: 24px;
            border-radius: 12px;
            margin: 20px 0;
        }

        .input-group {
            margin: 16px 0;
        }

        .input-group label {
            display: block;
            font-weight: 600;
            margin-bottom: 8px;
            color: #333;
        }

        .input-group input,
        .input-group select {
            width: 100%;
            padding: 12px;
            border: 2px solid #e0e0e0;
            border-radius: 8px;
            font-size: 1rem;
            transition: border-color 0.3s ease;
        }

        .input-group input:focus,
        .input-group select:focus {
            outline: none;
            border-color: #667eea;
        }

        .alert {
            padding: 16px;
            border-radius: 8px;
            margin: 16px 0;
        }

        .alert-info {
            background: #dbeafe;
            color: #1e40af;
            border-left: 4px solid #3b82f6;
        }

        .alert-warning {
            background: #fef3c7;
            color: #92400e;
            border-left: 4px solid #f59e0b;
        }

        @media (max-width: 768px) {
            .header h1 {
                font-size: 1.8rem;
            }

            .stats-grid {
                grid-template-columns: 1fr;
            }

            .chart-container {
                height: 300px;
            }

            .tabs {
                overflow-x: auto;
            }
        }
    </style>
</head>
<body>
    <div id="root"></div>

    <script type="text/babel">
        const { useState, useEffect, useRef } = React;

        // Category colors for consistent visualization
        const categoryColors = {
            'Groceries': '#10b981',
            'Entertainment': '#f59e0b',
            'Utilities': '#3b82f6',
            'Transport': '#8b5cf6',
            'Healthcare': '#ef4444',
            'Shopping': '#ec4899',
            'Dining': '#f97316',
            'Income': '#059669',
            'Other': '#6b7280'
        };

        function App() {
            const [file, setFile] = useState(null);
            const [transactions, setTransactions] = useState([]);
            const [analysis, setAnalysis] = useState(null);
            const [loading, setLoading] = useState(false);
            const [activeTab, setActiveTab] = useState('dashboard');
            const [dragOver, setDragOver] = useState(false);
            const [goals, setGoals] = useState({
                savingsRate: 20,
                monthlyDebt: 0,
                desiredLifestyle: 'moderate'
            });

            const fileInputRef = useRef(null);
            const chartRefs = {
                spending: useRef(null),
                trends: useRef(null),
                predictions: useRef(null)
            };

            const handleFileSelect = (selectedFile) => {
                setFile(selectedFile);
                parseFile(selectedFile);
            };

            const handleDrop = (e) => {
                e.preventDefault();
                setDragOver(false);
                const droppedFile = e.dataTransfer.files[0];
                if (droppedFile) {
                    handleFileSelect(droppedFile);
                }
            };

            const parseFile = async (file) => {
                setLoading(true);
                try {
                    if (file.name.endsWith('.csv')) {
                        Papa.parse(file, {
                            complete: (results) => {
                                processTransactions(results.data);
                            },
                            header: true,
                            skipEmptyLines: true
                        });
                    } else if (file.name.endsWith('.pdf')) {
                        // For PDF, we'll extract text and send to AI for parsing
                        const arrayBuffer = await file.arrayBuffer();
                        const pdf = await pdfjsLib.getDocument({ data: arrayBuffer }).promise;
                        let fullText = '';
                        
                        for (let i = 1; i <= pdf.numPages; i++) {
                            const page = await pdf.getPage(i);
                            const textContent = await page.getTextContent();
                            const pageText = textContent.items.map(item => item.str).join(' ');
                            fullText += pageText + '\n';
                        }
                        
                        await parseWithAI(fullText);
                    }
                } catch (error) {
                    console.error('Error parsing file:', error);
                    alert('Error parsing file. Please ensure it\'s a valid CSV or PDF bank statement.');
                    setLoading(false);
                }
            };

            const parseWithAI = async (text) => {
                try {
                    const response = await fetch('https://api.anthropic.com/v1/messages', {
                        method: 'POST',
                        headers: {
                            'Content-Type': 'application/json'
                        },
                        body: JSON.stringify({
                            model: 'claude-sonnet-4-20250514',
                            max_tokens: 4000,
                            messages: [{
                                role: 'user',
                                content: `Parse this bank statement text and extract transactions. Return ONLY a JSON array of transactions with this exact format:
[{"date": "YYYY-MM-DD", "description": "text", "amount": number, "category": "category"}]

Categories should be one of: Groceries, Entertainment, Utilities, Transport, Healthcare, Shopping, Dining, Income, Other

Income should have positive amounts, expenses should have negative amounts.

Bank statement text:
${text.substring(0, 15000)}`
                            }]
                        })
                    });

                    const data = await response.json();
                    const content = data.content[0].text;
                    const jsonMatch = content.match(/\[[\s\S]*\]/);
                    
                    if (jsonMatch) {
                        const parsedTransactions = JSON.parse(jsonMatch[0]);
                        processTransactions(parsedTransactions);
                    } else {
                        throw new Error('Could not parse transactions from AI response');
                    }
                } catch (error) {
                    console.error('AI parsing error:', error);
                    alert('Error parsing PDF. Please try a CSV file instead.');
                    setLoading(false);
                }
            };

            const processTransactions = (data) => {
                // Clean and normalize transactions
                const cleaned = data.filter(row => {
                    if (Array.isArray(row)) {
                        return row.length >= 3;
                    }
                    return row.date && (row.amount || row.Amount || row.amount);
                }).map(row => {
                    if (Array.isArray(row)) {
                        return {
                            date: row[0],
                            description: row[1] || 'Transaction',
                            amount: parseFloat(row[2]) || 0,
                            category: categorizeTransaction(row[1] || '')
                        };
                    }
                    return {
                        date: row.date || row.Date,
                        description: row.description || row.Description || 'Transaction',
                        amount: parseFloat(row.amount || row.Amount) || 0,
                        category: row.category || categorizeTransaction(row.description || row.Description || '')
                    };
                });

                setTransactions(cleaned);
                analyzeData(cleaned);
            };

            const categorizeTransaction = (description) => {
                const desc = description.toLowerCase();
                if (desc.includes('grocery') || desc.includes('supermarket') || desc.includes('food')) return 'Groceries';
                if (desc.includes('movie') || desc.includes('netflix') || desc.includes('spotify')) return 'Entertainment';
                if (desc.includes('electric') || desc.includes('water') || desc.includes('gas') || desc.includes('internet')) return 'Utilities';
                if (desc.includes('uber') || desc.includes('gas station') || desc.includes('transport')) return 'Transport';
                if (desc.includes('hospital') || desc.includes('pharmacy') || desc.includes('doctor')) return 'Healthcare';
                if (desc.includes('amazon') || desc.includes('store') || desc.includes('shop')) return 'Shopping';
                if (desc.includes('restaurant') || desc.includes('cafe') || desc.includes('dining')) return 'Dining';
                if (desc.includes('salary') || desc.includes('income') || desc.includes('deposit')) return 'Income';
                return 'Other';
            };

            const analyzeData = async (txns) => {
                const totalIncome = txns.filter(t => t.amount > 0).reduce((sum, t) => sum + t.amount, 0);
                const totalExpenses = Math.abs(txns.filter(t => t.amount < 0).reduce((sum, t) => sum + t.amount, 0));
                
                const categoryTotals = {};
                txns.filter(t => t.amount < 0).forEach(t => {
                    categoryTotals[t.category] = (categoryTotals[t.category] || 0) + Math.abs(t.amount);
                });

                // Get AI-powered insights
                const aiInsights = await getAIInsights(txns, totalIncome, totalExpenses, categoryTotals);

                setAnalysis({
                    totalIncome,
                    totalExpenses,
                    netSavings: totalIncome - totalExpenses,
                    categoryTotals,
                    aiInsights
                });

                setLoading(false);
                setActiveTab('dashboard');
                
                // Render charts after analysis is set
                setTimeout(() => renderCharts(categoryTotals, txns), 100);
            };

            const getAIInsights = async (txns, income, expenses, categories) => {
                try {
                    const response = await fetch('https://api.anthropic.com/v1/messages', {
                        method: 'POST',
                        headers: {
                            'Content-Type': 'application/json'
                        },
                        body: JSON.stringify({
                            model: 'claude-sonnet-4-20250514',
                            max_tokens: 2000,
                            messages: [{
                                role: 'user',
                                content: `Analyze this financial data and provide insights. Return ONLY a JSON object with this structure:
{
  "spendingPattern": "brief description of spending pattern",
  "topCategories": ["category1", "category2", "category3"],
  "prediction": "predicted monthly spending for next month as a number",
  "recommendedIncome": "recommended monthly income as a number based on ${goals.savingsRate}% savings rate and $${goals.monthlyDebt} monthly debt",
  "insights": ["insight 1", "insight 2", "insight 3"],
  "warnings": ["warning if any issues detected"]
}

Financial Summary:
- Total Income: $${income.toFixed(2)}
- Total Expenses: $${expenses.toFixed(2)}
- Net: $${(income - expenses).toFixed(2)}
- Categories: ${JSON.stringify(categories)}
- Goals: ${goals.savingsRate}% savings rate, $${goals.monthlyDebt} monthly debt
- Transaction count: ${txns.length}

Provide actionable financial insights and realistic predictions.`
                            }]
                        })
                    });

                    const data = await response.json();
                    const content = data.content[0].text;
                    const jsonMatch = content.match(/\{[\s\S]*\}/);
                    
                    if (jsonMatch) {
                        return JSON.parse(jsonMatch[0]);
                    }
                } catch (error) {
                    console.error('AI insights error:', error);
                }

                // Fallback insights
                return {
                    spendingPattern: "Moderate spending across multiple categories",
                    topCategories: Object.keys(categories).slice(0, 3),
                    prediction: expenses * 1.05,
                    recommendedIncome: (expenses / (1 - goals.savingsRate / 100)) + goals.monthlyDebt,
                    insights: [
                        "Track your spending to identify savings opportunities",
                        "Consider setting up automatic savings transfers",
                        "Review subscription services for potential savings"
                    ],
                    warnings: []
                };
            };

            const renderCharts = (categoryTotals, txns) => {
                // Spending by Category
                if (chartRefs.spending.current) {
                    const ctx = chartRefs.spending.current.getContext('2d');
                    if (chartRefs.spending.current.chart) {
                        chartRefs.spending.current.chart.destroy();
                    }
                    chartRefs.spending.current.chart = new Chart(ctx, {
                        type: 'doughnut',
                        data: {
                            labels: Object.keys(categoryTotals),
                            datasets: [{
                                data: Object.values(categoryTotals),
                                backgroundColor: Object.keys(categoryTotals).map(cat => categoryColors[cat] || '#6b7280')
                            }]
                        },
                        options: {
                            responsive: true,
                            maintainAspectRatio: false,
                            plugins: {
                                legend: {
                                    position: 'bottom'
                                },
                                title: {
                                    display: true,
                                    text: 'Spending by Category',
                                    font: { size: 16, weight: 'bold' }
                                }
                            }
                        }
                    });
                }

                // Spending Trends
                if (chartRefs.trends.current && txns.length > 0) {
                    const ctx = chartRefs.trends.current.getContext('2d');
                    if (chartRefs.trends.current.chart) {
                        chartRefs.trends.current.chart.destroy();
                    }

                    // Group by date
                    const dailyTotals = {};
                    txns.filter(t => t.amount < 0).forEach(t => {
                        const date = t.date;
                        dailyTotals[date] = (dailyTotals[date] || 0) + Math.abs(t.amount);
                    });

                    const sortedDates = Object.keys(dailyTotals).sort();
                    
                    chartRefs.trends.current.chart = new Chart(ctx, {
                        type: 'line',
                        data: {
                            labels: sortedDates,
                            datasets: [{
                                label: 'Daily Spending',
                                data: sortedDates.map(date => dailyTotals[date]),
                                borderColor: '#667eea',
                                backgroundColor: 'rgba(102, 126, 234, 0.1)',
                                tension: 0.4,
                                fill: true
                            }]
                        },
                        options: {
                            responsive: true,
                            maintainAspectRatio: false,
                            plugins: {
                                legend: {
                                    display: false
                                },
                                title: {
                                    display: true,
                                    text: 'Spending Trends Over Time',
                                    font: { size: 16, weight: 'bold' }
                                }
                            },
                            scales: {
                                y: {
                                    beginAtZero: true,
                                    ticks: {
                                        callback: (value) => '$' + value.toFixed(0)
                                    }
                                }
                            }
                        }
                    });
                }
            };

            const formatCurrency = (amount) => {
                return new Intl.NumberFormat('en-US', {
                    style: 'currency',
                    currency: 'USD'
                }).format(amount);
            };

            return (
                <div className="container">
                    <div className="header">
                        <h1>💰 AI Financial Advisor</h1>
                        <p>Upload your bank statement for intelligent spending analysis and personalized recommendations</p>
                    </div>

                    {!transactions.length && (
                        <div className="card">
                            <div 
                                className={`upload-section ${dragOver ? 'drag-over' : ''}`}
                                onClick={() => fileInputRef.current.click()}
                                onDrop={handleDrop}
                                onDragOver={(e) => { e.preventDefault(); setDragOver(true); }}
                                onDragLeave={() => setDragOver(false)}
                            >
                                <div className="upload-icon">📊</div>
                                <h2>Upload Your Bank Statement</h2>
                                <p style={{marginTop: '12px', color: '#666'}}>
                                    Drag & drop your CSV or PDF file here, or click to browse
                                </p>
                                <p style={{marginTop: '8px', fontSize: '0.9rem', color: '#999'}}>
                                    Supported formats: CSV, PDF
                                </p>
                                <input 
                                    type="file" 
                                    ref={fileInputRef}
                                    accept=".csv,.pdf"
                                    onChange={(e) => handleFileSelect(e.target.files[0])}
                                />
                            </div>

                            <div className="alert alert-info" style={{marginTop: '24px'}}>
                                <strong>📝 CSV Format:</strong> Your CSV should have columns for date, description, and amount. 
                                Income should be positive numbers, expenses should be negative numbers.
                            </div>
                        </div>
                    )}

                    {loading && (
                        <div className="card">
                            <div className="loading">
                                <div className="spinner"></div>
                                <h3>Analyzing your financial data...</h3>
                                <p>This may take a moment</p>
                            </div>
                        </div>
                    )}

                    {analysis && !loading && (
                        <>
                            <div className="tabs">
                                <button 
                                    className={`tab ${activeTab === 'dashboard' ? 'active' : ''}`}
                                    onClick={() => setActiveTab('dashboard')}
                                >
                                    Dashboard
                                </button>
                                <button 
                                    className={`tab ${activeTab === 'transactions' ? 'active' : ''}`}
                                    onClick={() => setActiveTab('transactions')}
                                >
                                    Transactions
                                </button>
                                <button 
                                    className={`tab ${activeTab === 'predictions' ? 'active' : ''}`}
                                    onClick={() => setActiveTab('predictions')}
                                >
                                    Predictions
                                </button>
                                <button 
                                    className={`tab ${activeTab === 'recommendations' ? 'active' : ''}`}
                                    onClick={() => setActiveTab('recommendations')}
                                >
                                    Recommendations
                                </button>
                            </div>

                            {activeTab === 'dashboard' && (
                                <>
                                    <div className="stats-grid">
                                        <div className="stat-card">
                                            <div className="stat-label">Total Income</div>
                                            <div className="stat-value">{formatCurrency(analysis.totalIncome)}</div>
                                        </div>
                                        <div className="stat-card">
                                            <div className="stat-label">Total Expenses</div>
                                            <div className="stat-value">{formatCurrency(analysis.totalExpenses)}</div>
                                        </div>
                                        <div className="stat-card">
                                            <div className="stat-label">Net Savings</div>
                                            <div className="stat-value">{formatCurrency(analysis.netSavings)}</div>
                                        </div>
                                        <div className="stat-card">
                                            <div className="stat-label">Savings Rate</div>
                                            <div className="stat-value">
                                                {((analysis.netSavings / analysis.totalIncome) * 100).toFixed(1)}%
                                            </div>
                                        </div>
                                    </div>

                                    <div className="card">
                                        <div className="chart-container">
                                            <canvas ref={chartRefs.spending}></canvas>
                                        </div>
                                    </div>

                                    <div className="card">
                                        <div className="chart-container">
                                            <canvas ref={chartRefs.trends}></canvas>
                                        </div>
                                    </div>

                                    <div className="card">
                                        <h2 style={{marginBottom: '16px'}}>💡 AI Insights</h2>
                                        {analysis.aiInsights.insights.map((insight, idx) => (
                                            <div key={idx} className="alert alert-info" style={{marginBottom: '12px'}}>
                                                {insight}
                                            </div>
                                        ))}
                                        {analysis.aiInsights.warnings.length > 0 && (
                                            analysis.aiInsights.warnings.map((warning, idx) => (
                                                <div key={idx} className="alert alert-warning">
                                                    ⚠️ {warning}
                                                </div>
                                            ))
                                        )}
                                    </div>

                                    <button 
                                        className="btn"
                                        onClick={() => {
                                            setTransactions([]);
                                            setAnalysis(null);
                                            setFile(null);
                                        }}
                                    >
                                        Upload New Statement
                                    </button>
                                </>
                            )}

                            {activeTab === 'transactions' && (
                                <div className="card">
                                    <h2 style={{marginBottom: '20px'}}>Transaction History</h2>
                                    <div style={{overflowX: 'auto'}}>
                                        <table className="transactions-table">
                                            <thead>
                                                <tr>
                                                    <th>Date</th>
                                                    <th>Description</th>
                                                    <th>Category</th>
                                                    <th>Amount</th>
                                                </tr>
                                            </thead>
                                            <tbody>
                                                {transactions.slice(0, 100).map((txn, idx) => (
                                                    <tr key={idx}>
                                                        <td>{txn.date}</td>
                                                        <td>{txn.description}</td>
                                                        <td>
                                                            <span 
                                                                className="category-badge"
                                                                style={{
                                                                    background: categoryColors[txn.category] + '20',
                                                                    color: categoryColors[txn.category]
                                                                }}
                                                            >
                                                                {txn.category}
                                                            </span>
                                                        </td>
                                                        <td className={txn.amount >= 0 ? 'amount-positive' : 'amount-negative'}>
                                                            {formatCurrency(txn.amount)}
                                                        </td>
                                                    </tr>
                                                ))}
                                            </tbody>
                                        </table>
                                    </div>
                                    {transactions.length > 100 && (
                                        <p style={{marginTop: '16px', color: '#666', textAlign: 'center'}}>
                                            Showing first 100 of {transactions.length} transactions
                                        </p>
                                    )}
                                </div>
                            )}

                            {activeTab === 'predictions' && (
                                <div className="card">
                                    <h2 style={{marginBottom: '20px'}}>📈 Spending Predictions</h2>
                                    
                                    <div className="prediction-card">
                                        <h3 style={{marginBottom: '12px'}}>Next Month Prediction</h3>
                                        <div className="insight-text">
                                            Based on your spending patterns, we predict your expenses next month will be approximately:
                                        </div>
                                        <div style={{fontSize: '2.5rem', fontWeight: 'bold', marginTop: '12px'}}>
                                            {formatCurrency(analysis.aiInsights.prediction)}
                                        </div>
                                    </div>

                                    <div className="alert alert-info">
                                        <strong>Spending Pattern:</strong> {analysis.aiInsights.spendingPattern}
                                    </div>

                                    <h3 style={{marginTop: '24px', marginBottom: '16px'}}>Top Spending Categories</h3>
                                    {analysis.aiInsights.topCategories.map((cat, idx) => (
                                        <div key={idx} style={{
                                            background: categoryColors[cat] + '20',
                                            padding: '16px',
                                            borderRadius: '8px',
                                            marginBottom: '12px',
                                            borderLeft: `4px solid ${categoryColors[cat]}`
                                        }}>
                                            <strong>{cat}</strong>: {formatCurrency(analysis.categoryTotals[cat])}
                                        </div>
                                    ))}
                                </div>
                            )}

                            {activeTab === 'recommendations' && (
                                <div className="card">
                                    <h2 style={{marginBottom: '20px'}}>🎯 Income Recommendations</h2>
                                    
                                    <div className="goal-input-section">
                                        <h3 style={{marginBottom: '16px'}}>Your Financial Goals</h3>
                                        
                                        <div className="input-group">
                                            <label>Desired Savings Rate (%)</label>
                                            <input 
                                                type="number"
                                                value={goals.savingsRate}
                                                onChange={(e) => setGoals({...goals, savingsRate: parseFloat(e.target.value)})}
                                                min="0"
                                                max="100"
                                            />
                                        </div>

                                        <div className="input-group">
                                            <label>Monthly Debt Payment ($)</label>
                                            <input 
                                                type="number"
                                                value={goals.monthlyDebt}
                                                onChange={(e) => setGoals({...goals, monthlyDebt: parseFloat(e.target.value)})}
                                                min="0"
                                            />
                                        </div>

                                        <div className="input-group">
                                            <label>Desired Lifestyle</label>
                                            <select 
                                                value={goals.desiredLifestyle}
                                                onChange={(e) => setGoals({...goals, desiredLifestyle: e.target.value})}
                                            >
                                                <option value="frugal">Frugal</option>
                                                <option value="moderate">Moderate</option>
                                                <option value="comfortable">Comfortable</option>
                                            </select>
                                        </div>

                                        <button 
                                            className="btn"
                                            onClick={() => {
                                                setLoading(true);
                                                analyzeData(transactions);
                                            }}
                                        >
                                            Recalculate Recommendations
                                        </button>
                                    </div>

                                    <div className="recommendation-card">
                                        <h3 style={{marginBottom: '12px'}}>Recommended Monthly Income</h3>
                                        <div className="insight-text">
                                            To achieve your {goals.savingsRate}% savings goal and cover your expenses including ${goals.monthlyDebt} in debt payments:
                                        </div>
                                        <div style={{fontSize: '2.5rem', fontWeight: 'bold', marginTop: '12px'}}>
                                            {formatCurrency(analysis.aiInsights.recommendedIncome)}
                                        </div>
                                    </div>

                                    <div className="alert alert-info">
                                        <strong>Current Status:</strong><br/>
                                        Your current income is {formatCurrency(analysis.totalIncome)} per month. 
                                        {analysis.totalIncome >= analysis.aiInsights.recommendedIncome ? 
                                            ' You\'re meeting your income target! 🎉' : 
                                            ` To reach your goals, you'd need an additional ${formatCurrency(analysis.aiInsights.recommendedIncome - analysis.totalIncome)} per month.`
                                        }
                                    </div>

                                    <h3 style={{marginTop: '24px', marginBottom: '16px'}}>Budget Breakdown</h3>
                                    <div style={{background: '#f8f9ff', padding: '20px', borderRadius: '8px'}}>
                                        <div style={{marginBottom: '12px', display: 'flex', justifyContent: 'space-between'}}>
                                            <strong>Recommended Income:</strong>
                                            <span>{formatCurrency(analysis.aiInsights.recommendedIncome)}</span>
                                        </div>
                                        <div style={{marginBottom: '12px', display: 'flex', justifyContent: 'space-between'}}>
                                            <span>Current Expenses:</span>
                                            <span>{formatCurrency(analysis.totalExpenses)}</span>
                                        </div>
                                        <div style={{marginBottom: '12px', display: 'flex', justifyContent: 'space-between'}}>
                                            <span>Debt Payments:</span>
                                            <span>{formatCurrency(goals.monthlyDebt)}</span>
                                        </div>
                                        <div style={{marginBottom: '12px', display: 'flex', justifyContent: 'space-between'}}>
                                            <span>Target Savings ({goals.savingsRate}%):</span>
                                            <span>{formatCurrency(analysis.aiInsights.recommendedIncome * (goals.savingsRate / 100))}</span>
                                        </div>
                                        <hr style={{margin: '12px 0', border: 'none', borderTop: '2px solid #667eea'}} />
                                        <div style={{display: 'flex', justifyContent: 'space-between', fontSize: '1.2rem', fontWeight: 'bold'}}>
                                            <span>Total:</span>
                                            <span>{formatCurrency(analysis.aiInsights.recommendedIncome)}</span>
                                        </div>
                                    </div>
                                </div>
                            )}
                        </>
                    )}
                </div>
            );
        }

        ReactDOM.render(<App />, document.getElementById('root'));
    </script>
</body>
</html>
