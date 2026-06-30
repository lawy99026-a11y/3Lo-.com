<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>صندوق ابناء علي بن محمد </title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.js"></script>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@tabler/icons-webfont@2.44.0/tabler-icons.min.css">
<style>
:root {
  --primary:#006a7c; --primary-light:#EEEDFE; --primary-mid:#7F77DD;
  --gold:#D97706; --gold-light:#FEF3C7;
  --success:#059669; --success-light:#D1FAE5;
  --danger:#DC2626; --danger-light:#FEE2E2;
  --border:#E5E7EB; --text:#111827; --text-muted:#6B7280;
  --neutral-light:#F9FAFB; --radius:12px;
}
*{box-sizing:border-box;margin:0;padding:0;}
body{font-family:'Segoe UI',Tahoma,sans-serif;background:#F3F4F6;color:var(--text);min-height:100vh;}
.app{display:flex;min-height:100vh;}
.sidebar{width:270px;background:var(--primary);color:white;flex-shrink:0;display:flex;flex-direction:column;overflow-y:auto;}
.sidebar-header{padding:1.25rem 1rem;border-bottom:1px solid rgba(255,255,255,.12);}
.sidebar-header h1{font-size:1.1rem;font-weight:700;display:flex;align-items:center;gap:8px;}
.sidebar-header p{font-size:11px;opacity:.6;margin-top:3px;}
.sidebar-section{padding:.75rem 1rem .25rem;font-size:10px;text-transform:uppercase;letter-spacing:.08em;opacity:.5;}
.nav-tab-btn{width:100%;padding:.5rem .75rem;border-radius:7px;border:none;background:rgba(255,255,255,.08);color:rgba(255,255,255,.75);font-family:inherit;font-size:13px;cursor:pointer;display:flex;align-items:center;gap:7px;transition:background .15s;text-align:right;}
.nav-tab-btn:hover{background:rgba(255,255,255,.15);}
.nav-tab-btn.active{background:rgba(255,255,255,.22);color:white;font-weight:600;}
.occasion-item{display:flex;align-items:center;gap:8px;padding:.55rem 1rem;cursor:pointer;transition:background .15s;position:relative;}
.occasion-item:hover{background:rgba(255,255,255,.1);}
.occasion-item.active{background:rgba(255,255,255,.18);}
.occasion-item .occ-icon{width:30px;height:30px;border-radius:8px;background:rgba(255,255,255,.15);display:flex;align-items:center;justify-content:center;font-size:14px;flex-shrink:0;}
.occasion-item .occ-info{flex:1;min-width:0;}
.occasion-item .occ-name{font-size:13px;font-weight:500;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;}
.occasion-item .occ-date{font-size:11px;opacity:.6;}
.occasion-item .occ-del{width:60px;height:26px;display:flex;align-items:center;justify-content:center;background-color:rgb(15,15,15);border:none;color:white;font-weight:600;gap:4px;cursor:pointer;box-shadow:5px 5px 10px rgba(0,0,0,.2);position:relative;overflow:hidden;transition-duration:.3s;flex-shrink:0;font-size:11px;font-family:inherit;border-radius:4px;}
.occasion-item .occ-del::before{width:60px;height:60px;position:absolute;content:"";background-color:white;border-radius:50%;left:-100%;top:0;transition-duration:.3s;mix-blend-mode:difference;}
.occasion-item .occ-del:hover::before{transition-duration:.3s;transform:translate(100%,-50%);border-radius:0;}
.occasion-item .occ-del:active{transform:translate(3px,3px);}
.add-occ-btn{margin:1rem;padding:.6rem;border-radius:8px;border:1px dashed rgba(255,255,255,.3);background:none;color:white;cursor:pointer;font-size:13px;font-family:inherit;display:flex;align-items:center;justify-content:center;gap:6px;transition:background .15s;}
.add-occ-btn:hover{background:rgba(255,255,255,.1);}
.content{flex:1;overflow:auto;}
.topbar{background:white;border-bottom:1px solid var(--border);padding:.85rem 1.5rem;display:flex;align-items:center;justify-content:space-between;gap:1rem;position:sticky;top:0;z-index:10;}
.topbar h2{font-size:1.1rem;font-weight:600;}
.topbar-meta{font-size:12px;color:var(--text-muted);display:flex;align-items:center;gap:12px;}
.main{padding:1.25rem 1.5rem;max-width:920px;}
.stats-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:10px;margin-bottom:1.25rem;}
.stat-card{background:white;border-radius:var(--radius);padding:.9rem 1rem;border:1px solid var(--border);}
.stat-card .label{font-size:11px;color:var(--text-muted);margin-bottom:3px;}
.stat-card .value{font-size:20px;font-weight:700;}
.stat-card.s-total .value{color:var(--primary);}
.stat-card.s-paid .value{color:var(--success);}
.stat-card.s-unpaid .value{color:var(--danger);}
.stat-card.s-members .value{color:var(--gold);}
.section{background:white;border-radius:var(--radius);border:1px solid var(--border);margin-bottom:1.1rem;overflow:hidden;}
.section-header{padding:.85rem 1.1rem;border-bottom:1px solid var(--border);display:flex;align-items:center;justify-content:space-between;}
.section-header h3{font-size:.95rem;font-weight:600;}
.section-body{padding:1.1rem;}
.form-row{display:flex;gap:8px;flex-wrap:wrap;align-items:flex-end;}
.form-group{display:flex;flex-direction:column;gap:4px;flex:1;min-width:130px;}
.form-group label{font-size:12px;color:var(--text-muted);}
.form-group input,.form-group select,.form-group textarea{padding:7px 10px;border:1px solid var(--border);border-radius:7px;font-size:13px;font-family:inherit;outline:none;background:var(--neutral-light);transition:border-color .15s;}
.form-group input:focus,.form-group select:focus,.form-group textarea:focus{border-color:var(--primary-mid);}
.form-group textarea{resize:vertical;min-height:60px;}
.btn{padding:8px 16px;border-radius:7px;font-size:13px;font-family:inherit;cursor:pointer;border:none;font-weight:500;transition:opacity .15s;display:inline-flex;align-items:center;gap:5px;}
.btn:hover{opacity:.85;}
.btn-primary{background:var(--primary);color:white;}
.btn-success{background:var(--success);color:white;}
.btn-danger{background:var(--danger-light);color:var(--danger);border:1px solid #FECACA;}
.btn-ghost{background:none;border:1px solid var(--border);color:var(--text);}
.btn-sm{padding:4px 9px;font-size:12px;border-radius:5px;}
table{width:100%;border-collapse:collapse;font-size:13px;}
th{background:var(--neutral-light);padding:8px 10px;text-align:right;font-weight:500;color:var(--text-muted);font-size:11px;}
td{padding:9px 10px;border-top:1px solid var(--border);}
tr:hover td{background:#FAFAFA;}
.badge{display:inline-flex;align-items:center;gap:3px;padding:2px 9px;border-radius:20px;font-size:11px;font-weight:500;}
.badge-paid{background:var(--success-light);color:#065F46;}
.badge-unpaid{background:var(--danger-light);color:#991B1B;}
.badge-partial{background:var(--gold-light);color:#92400E;}
.member-row{display:flex;align-items:center;gap:9px;padding:8px 0;border-top:1px solid var(--border);}
.avatar{width:34px;height:34px;border-radius:50%;background:var(--primary-light);display:flex;align-items:center;justify-content:center;font-size:12px;font-weight:700;color:var(--primary);flex-shrink:0;}
.member-info{flex:1;}
.member-name{font-size:13px;font-weight:500;}
.member-sub{font-size:11px;color:var(--text-muted);}
.progress-bar-wrap{height:5px;background:var(--border);border-radius:3px;margin-top:4px;}
.progress-bar{height:100%;border-radius:3px;}
.empty{text-align:center;color:var(--text-muted);padding:1.5rem;font-size:13px;}
.delete-btn{background:none;border:none;cursor:pointer;color:#EF4444;padding:4px;border-radius:4px;}
.delete-btn:hover{background:var(--danger-light);}
.note-card{background:#FFFBEB;border:1px solid #FDE68A;border-radius:10px;padding:.9rem 1rem;margin-bottom:1rem;font-size:13px;line-height:1.6;color:#78350F;}
.note-card .note-label{font-size:10px;text-transform:uppercase;letter-spacing:.06em;color:#D97706;font-weight:600;margin-bottom:4px;}
.modal-bg{position:fixed;inset:0;background:rgba(0,0,0,.45);z-index:100;display:flex;align-items:center;justify-content:center;padding:1rem;}
.modal{background:white;border-radius:14px;width:100%;max-width:480px;overflow:hidden;max-height:90vh;overflow-y:auto;}
.modal-header{padding:1rem 1.25rem;border-bottom:1px solid var(--border);display:flex;align-items:center;justify-content:space-between;}
.modal-header h3{font-size:1rem;font-weight:600;}
.modal-body{padding:1.25rem;}
.modal-footer{padding:.9rem 1.25rem;border-top:1px solid var(--border);display:flex;justify-content:flex-end;gap:8px;}
.close-btn{background:none;border:none;cursor:pointer;color:var(--text-muted);font-size:18px;padding:2px;}
.empty-state{display:flex;flex-direction:column;align-items:center;justify-content:center;padding:4rem 2rem;gap:1rem;color:var(--text-muted);}
.empty-state i{font-size:48px;opacity:.3;}
.empty-state p{font-size:14px;}
.occ-card{background:white;border-radius:var(--radius);border:1px solid var(--border);margin-bottom:1.1rem;overflow:hidden;}
.occ-card-header{padding:.85rem 1.1rem;border-bottom:1px solid var(--border);display:flex;align-items:center;justify-content:space-between;gap:.5rem;flex-wrap:wrap;}
.occ-card-title{font-size:.95rem;font-weight:600;display:flex;align-items:center;gap:6px;}
.occ-card-meta{font-size:11px;color:var(--text-muted);}
.occ-card-body{display:grid;grid-template-columns:1fr 1fr;}
.occ-col{padding:.85rem 1rem;}
.occ-col:first-child{border-left:1px solid var(--border);}
.occ-col-title{font-size:11px;font-weight:600;margin-bottom:.5rem;display:flex;align-items:center;gap:5px;}
.occ-col-title.paid-title{color:var(--success);}
.occ-col-title.unpaid-title{color:var(--danger);}
.occ-person{display:flex;align-items:center;gap:7px;padding:5px 0;border-top:1px solid var(--border);}
.occ-person:first-of-type{border-top:none;}
.occ-person .sm-avatar{width:28px;height:28px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:11px;font-weight:700;flex-shrink:0;}
.occ-card-footer{padding:.65rem 1rem;background:var(--neutral-light);border-top:1px solid var(--border);display:flex;align-items:center;gap:1rem;font-size:12px;color:var(--text-muted);}
.prog-mini{flex:1;height:5px;background:var(--border);border-radius:3px;overflow:hidden;}
.prog-mini-fill{height:100%;border-radius:3px;background:var(--primary-mid);}
.chart-wrap{height:220px;position:relative;}
.fin-occ-block{background:white;border-radius:var(--radius);border:1px solid var(--border);margin-bottom:1.25rem;overflow:hidden;}
.fin-occ-header{padding:.85rem 1.1rem;border-bottom:1px solid var(--border);display:flex;align-items:center;justify-content:space-between;gap:.5rem;flex-wrap:wrap;}
.fin-occ-header h3{font-size:.95rem;font-weight:600;display:flex;align-items:center;gap:7px;}
.fin-total-row{padding:.8rem 1.1rem;display:flex;align-items:center;justify-content:space-between;font-size:13px;font-weight:700;}
.balance-box{border-radius:var(--radius);padding:1rem 1.5rem;display:flex;align-items:center;justify-content:space-between;margin-bottom:1.5rem;color:white;}
.balance-box.pos{background:var(--success);}
.balance-box.neg{background:var(--danger);}
.balance-box .bl-lbl{font-size:13px;opacity:.85;}
.balance-box .bl-val{font-size:24px;font-weight:700;}
.income-entry-row{display:flex;align-items:center;gap:9px;padding:9px 0;border-top:1px solid var(--border);}
.income-entry-row:first-child{border-top:none;}

.inc-filter-box{background:white;border-radius:var(--radius);border:1px solid var(--border);padding:1rem;margin-bottom:1.1rem;}
.inc-filter-inner{display:flex;gap:1rem;flex-wrap:wrap;align-items:flex-start;}
.inc-filter-label{font-size:11px;color:var(--text-muted);margin-bottom:6px;font-weight:500;text-transform:uppercase;letter-spacing:.05em;}
.inc-year-col{flex:0 0 auto;min-width:130px;}
.inc-month-col{flex:1;min-width:0;}
.year-pill{display:block;width:100%;padding:6px 12px;border-radius:7px;border:1px solid var(--border);cursor:pointer;font-family:inherit;font-size:13px;background:var(--neutral-light);color:var(--text-muted);transition:all .15s;text-align:right;margin-bottom:5px;}
.year-pill:last-child{margin-bottom:0;}
.year-pill.active{background:var(--success);color:white;border-color:var(--success);font-weight:600;}
.year-pill:hover:not(.active){background:#F0FDF4;border-color:#86EFAC;color:#065F46;}
.month-pills{display:flex;flex-wrap:wrap;gap:6px;}
.month-pill{padding:5px 13px;border-radius:20px;border:1px solid var(--border);cursor:pointer;font-family:inherit;font-size:12px;background:var(--neutral-light);color:var(--text-muted);transition:all .15s;white-space:nowrap;}
.month-pill.active{background:#0d9488;color:white;border-color:#0d9488;font-weight:500;}
.month-pill:hover:not(.active){background:#F0FDFA;border-color:#5EEAD4;color:#0f766e;}
.hijri-chart-wrap{overflow-x:auto;padding:.75rem 1rem 1rem;}
.hijri-bars{display:flex;gap:8px;min-width:max-content;align-items:flex-end;height:110px;}
.h-bar-col{display:flex;flex-direction:column;align-items:center;gap:3px;min-width:48px;}
.h-bar{width:36px;border-radius:5px 5px 0 0;transition:height .3s;min-height:2px;}
.h-bar.inc{background:var(--success);}
.h-bar.exp{background:var(--danger);}
.h-bar-lbl{font-size:9px;color:var(--text-muted);text-align:center;white-space:nowrap;max-width:52px;overflow:hidden;text-overflow:ellipsis;}
.h-bar-val{font-size:9px;font-weight:600;}

@media(max-width:700px){
  .sidebar{width:100%;}
  .app{flex-direction:column;}
  .occ-card-body{grid-template-columns:1fr;}
  .occ-col:first-child{border-left:none;border-bottom:1px solid var(--border);}
  .inc-filter-inner{flex-direction:column;}
}
</style>
</head>
<body>
<div class="app">

<!-- ══ SIDEBAR ══ -->
<div class="sidebar">
  <div class="sidebar-header">
    <h1><i class="ti ti-users"></i> صندوق ابناء علي بن محمد  </h1>
    <p>تتبع المناسبات والمدفوعات</p>
  </div>
  <div style="padding:.5rem .75rem;display:flex;flex-direction:column;gap:4px;margin-top:.25rem;">
    <button class="nav-tab-btn active" id="navMain"     onclick="switchNav('main')">    <i class="ti ti-layout-dashboard"></i> الرئيسية</button>
    <button class="nav-tab-btn"        id="navOverview" onclick="switchNav('overview')"><i class="ti ti-list-check"></i> القائمة العامة</button>
    <button class="nav-tab-btn"        id="navIncome"   onclick="switchNav('income')">  <i class="ti ti-arrow-bar-up"></i> الإيرادات</button>
    <button class="nav-tab-btn"        id="navExpense"  onclick="switchNav('expense')"> <i class="ti ti-arrow-bar-down"></i> المصروفات</button>
  </div>
  <div class="sidebar-section">المناسبات</div>
  <div id="occasionList"></div>
  <button class="add-occ-btn" onclick="openAddOccasion()">
    <i class="ti ti-plus"></i> إضافة مناسبة جديدة
  </button>
</div>

<!-- ══ CONTENT ══ -->
<div class="content">

  <div id="emptyState" class="empty-state" style="display:none">
    <i class="ti ti-calendar-event"></i>
    <p>اختر مناسبة من القائمة أو أضف مناسبة جديدة</p>
    <button class="btn btn-primary" onclick="openAddOccasion()"><i class="ti ti-plus"></i> مناسبة جديدة</button>
  </div>

  <!-- ── OVERVIEW ── -->
  <div id="overviewView" style="display:none">
    <div class="topbar">
      <div>
        <h2><i class="ti ti-list-check"></i> القائمة العامة</h2>
        <div class="topbar-meta">جميع المناسبات — من دفع ومن لم يدفع</div>
      </div>
    </div>
    <div class="main" id="overviewContent"></div>
  </div>

  <!-- ── INCOME PAGE ── -->
  <div id="incomeView" style="display:none">
    <div class="topbar">
      <div>
        <h2 style="color:var(--success)"><i class="ti ti-arrow-bar-up"></i> ميزانية العائلة — الإيرادات</h2>
        <div class="topbar-meta">إيرادات مستقلة — الصندوق العام للعائلة</div>
      </div>
    </div>
    <div class="main" style="max-width:960px">
      <div class="section" style="margin-bottom:1.1rem">
        <div class="section-header"><h3><i class="ti ti-plus"></i> إضافة إيراد جديد</h3></div>
        <div class="section-body">
          <div class="form-row">
            <div class="form-group" style="min-width:130px"><label>الاسم / المصدر *</label><input type="text" id="incSourceInput" placeholder="مثال: خالد — راتب — هدية"></div>
            <div class="form-group"><label>المبلغ (ر.س) *</label><input type="number" id="incAmountInput" placeholder="0" min="0"></div>
            <div class="form-group" style="min-width:60px;max-width:80px"><label>يوم هـ</label><input type="number" id="incHD" min="1" max="30" style="text-align:center" placeholder="اليوم"></div>
            <div class="form-group" style="min-width:145px"><label>الشهر هـ</label><select id="incHM"></select></div>
            <div class="form-group" style="min-width:80px;max-width:100px"><label>السنة هـ</label><input type="number" id="incHY" min="1400" max="1600" style="text-align:center" placeholder="السنة"></div>
            <div class="form-group" style="min-width:140px"><label>ملاحظة</label><input type="text" id="incNoteInput" placeholder="تفاصيل إضافية"></div>
            <button class="btn btn-success" style="align-self:flex-end" onclick="addIncomeEntry()"><i class="ti ti-plus"></i> إضافة</button>
          </div>
        </div>
      </div>
      <div id="incomeContent"></div>
    </div>
  </div>

  <!-- ── EXPENSE PAGE ── -->
  <div id="expenseView" style="display:none">
    <div class="topbar">
      <div>
        <h2 style="color:var(--danger)"><i class="ti ti-arrow-bar-down"></i> قائمة المصروفات</h2>
        <div class="topbar-meta">مرتبطة بالمناسبات — ما صُرف على كل مناسبة</div>
      </div>
    </div>
    <div class="main" id="expenseContent" style="max-width:960px"></div>
  </div>

  <!-- ── OCCASION VIEW ── -->
  <div id="occasionView" style="display:none">
    <div class="topbar">
      <div>
        <h2 id="viewTitle"></h2>
        <div class="topbar-meta">
          <span><i class="ti ti-calendar"></i> <span id="viewDate"></span></span>
          <span id="viewDateCount"></span>
        </div>
      </div>
      <div style="display:flex;gap:6px">
        <button class="btn btn-ghost btn-sm" onclick="editOccasion()"><i class="ti ti-edit"></i> تعديل</button>
        <button class="btn btn-danger btn-sm" onclick="deleteCurrentOccasion()"><i class="ti ti-trash"></i> حذف</button>
      </div>
    </div>
    <div class="main">
      <div id="noteDisplay" class="note-card" style="display:none">
        <div class="note-label"><i class="ti ti-notes"></i> ملاحظة المناسبة</div>
        <div id="noteText"></div>
      </div>
      <div class="stats-grid">
        <div class="stat-card s-total"><div class="label">إجمالي المطلوب</div><div class="value" id="statTotal">—</div></div>
        <div class="stat-card s-paid"><div class="label">إجمالي المدفوع</div><div class="value" id="statPaid">—</div></div>
        <div class="stat-card s-unpaid"><div class="label">المتبقي</div><div class="value" id="statUnpaid">—</div></div>
        <div class="stat-card s-members"><div class="label">عدد الأعضاء</div><div class="value" id="statMembers">—</div></div>
      </div>
      <div class="section">
        <div class="section-header"><h3><i class="ti ti-user-plus"></i> إضافة عضو للمناسبة</h3></div>
        <div class="section-body">
          <div class="form-row">
            <div class="form-group"><label>اسم العضو</label><input type="text" id="memberName" placeholder="مثال: خالد"></div>
            <div class="form-group"><label>المبلغ المطلوب (ر.س)</label><input type="number" id="memberAmount" placeholder="500" min="0"></div>
            <button class="btn btn-primary" onclick="addMember()"><i class="ti ti-plus"></i> إضافة</button>
          </div>
          <div id="membersList" style="margin-top:.75rem"></div>
        </div>
      </div>
      <div class="section">
        <div class="section-header"><h3><i class="ti ti-cash"></i> تسجيل دفعة</h3></div>
        <div class="section-body">
          <div class="form-row">
            <div class="form-group"><label>العضو</label><select id="payMember"></select></div>
            <div class="form-group"><label>المبلغ (ر.س)</label><input type="number" id="payAmount" placeholder="0" min="0"></div>
            <div class="form-group" style="min-width:160px"><label>ملاحظة</label><input type="text" id="payNote" placeholder="مثال: دفع كاش"></div>
            <button class="btn btn-success" onclick="addPayment()"><i class="ti ti-send"></i> تسجيل</button>
          </div>
        </div>
      </div>
      <div class="section">
        <div class="section-header">
          <h3><i class="ti ti-history"></i> سجل المدفوعات</h3>
          <button class="btn btn-danger btn-sm" onclick="clearPayments()"><i class="ti ti-trash"></i> مسح الكل</button>
        </div>
        <div style="overflow-x:auto">
          <table>
            <thead><tr><th>#</th><th>الاسم</th><th>المبلغ</th><th>التاريخ (هجري)</th><th>ملاحظة</th><th>الحالة</th><th></th></tr></thead>
            <tbody id="paymentsTable"></tbody>
          </table>
        </div>
      </div>
      <div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:1rem;margin-bottom:1.1rem;">
        <div class="section" style="margin:0">
          <div class="section-header"><h3 style="color:var(--success)"><i class="ti ti-check-circle"></i> من دفع</h3><span id="paidCount" style="font-size:11px;color:var(--text-muted)"></span></div>
          <div class="section-body" id="paidList"><div class="empty">لا يوجد بعد</div></div>
        </div>
        <div class="section" style="margin:0">
          <div class="section-header"><h3 style="color:var(--danger)"><i class="ti ti-clock"></i> من لم يدفع</h3><span id="unpaidCount" style="font-size:11px;color:var(--text-muted)"></span></div>
          <div class="section-body" id="unpaidList"><div class="empty">لا يوجد بعد</div></div>
        </div>
      </div>
      <div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:1rem;margin-bottom:1.1rem;">
        <div class="section" style="margin:0">
          <div class="section-header"><h3><i class="ti ti-chart-donut"></i> نسبة التحصيل</h3></div>
          <div class="section-body">
            <div class="chart-wrap"><canvas id="donutChart"></canvas></div>
            <div id="chartLegend" style="display:flex;gap:14px;justify-content:center;margin-top:8px;font-size:12px;color:var(--text-muted)"></div>
          </div>
        </div>
        <div class="section" style="margin:0">
          <div class="section-header"><h3><i class="ti ti-chart-bar"></i> تقدم كل عضو</h3></div>
          <div class="section-body" id="memberProgress"></div>
        </div>
      </div>
    </div>
  </div>
</div>
</div>

<!-- MODAL: Occasion -->
<div class="modal-bg" id="occasionModal" style="display:none" onclick="if(event.target===this)closeOccasionModal()">
  <div class="modal">
    <div class="modal-header">
      <h3 id="modalTitle">إضافة مناسبة</h3>
      <button class="close-btn" onclick="closeOccasionModal()"><i class="ti ti-x"></i></button>
    </div>
    <div class="modal-body">
      <div class="form-group" style="margin-bottom:.85rem">
        <label>اسم المناسبة *</label>
        <input type="text" id="occName" placeholder="مثال: زواج واحد من العائلة — ">
      </div>
      <div class="form-row" style="margin-bottom:.85rem">
        <div class="form-group" style="min-width:60px;max-width:80px">
          <label>يوم هـ</label>
          <input type="number" id="occHD" min="1" max="30" style="text-align:center" placeholder="اليوم">
        </div>
        <div class="form-group" style="min-width:145px">
          <label>الشهر هـ</label>
          <select id="occHM"></select>
        </div>
        <div class="form-group" style="min-width:80px;max-width:100px">
          <label>السنة هـ</label>
          <input type="number" id="occHY" min="1400" max="1600" style="text-align:center" placeholder="السنة">
        </div>
        <div class="form-group">
          <label>الأيقونة</label>
          <select id="occIcon">
            <option value="💍">💍 زواج</option>
            <option value="💰">💰 فزعه</option>
            <option value="🍽️">🍽️ مناسبة</option>
            <option value="🏕️">🏕️ طلعه</option>
            <option value="💀">💀 وفاه</option>
          </select>
        </div>
      </div>
      <!-- حقل مخفي للتاريخ الميلادي المحوّل -->
      <input type="hidden" id="occDate">
      <div id="occDatePreview" style="font-size:11px;color:var(--text-muted);margin-top:-8px;margin-bottom:.85rem;padding:0 2px"></div>
        <div class="form-group">
        <label>ملاحظة</label>
        <textarea id="occNote" placeholder="مثال: كل واحد يدفع 500 ريال. الدفع قبل 15/7"></textarea>
      </div>
    </div>
    <div class="modal-footer">
      <button class="btn btn-ghost" onclick="closeOccasionModal()">إلغاء</button>
      <button class="btn btn-primary" id="modalSaveBtn" onclick="saveOccasion()"><i class="ti ti-check"></i> حفظ</button>
    </div>
  </div>
</div>

<!-- MODAL: Add Expense -->
<div class="modal-bg" id="expModal" style="display:none" onclick="if(event.target===this)closeExpModal()">
  <div class="modal">
    <div class="modal-header">
      <h3>إضافة مصروف</h3>
      <button class="close-btn" onclick="closeExpModal()"><i class="ti ti-x"></i></button>
    </div>
    <div class="modal-body">
      <div class="form-group" style="margin-bottom:.85rem">
        <label>المناسبة</label>
        <input type="text" id="expOccName" readonly style="background:#eee">
      </div>
      <div class="form-group" style="margin-bottom:.85rem">
        <label>المبلغ (ر.س) *</label>
        <input type="number" id="expAmount" placeholder="0" min="0">
      </div>
      <div class="form-group">
        <label>الملاحظات</label>
        <input type="text" id="expNote" placeholder="مثال: دفع فاتورة البيت">
      </div>
    </div>
    <div class="modal-footer">
      <button class="btn btn-ghost" onclick="closeExpModal()">إلغاء</button>
      <button class="btn btn-danger" onclick="saveExp()"><i class="ti ti-check"></i> إضافة</button>
    </div>
  </div>
</div>

<script>
// ══ DB ══
let db = JSON.parse(localStorage.getItem('fm4_db') || '{"occasions":[],"members":[],"payments":[],"expenses":[],"incomeEntries":[]}');
if (!db.expenses)      db.expenses = [];
if (!db.incomeEntries) db.incomeEntries = [];

let currentOccId  = null;
let editingOccId  = null;
let currentNav    = 'main';
let expModalOccId = null;
let donutChart    = null;

let incSelectedYear  = null;
let incSelectedMonth = null;

function saveDB() { localStorage.setItem('fm4_db', JSON.stringify(db)); }

// ══ HELPERS ══
function fmt(n) { return Number(n).toLocaleString('ar-SA') + ' ر.س'; }
function initials(n) { return n.trim().slice(0,2); }
function todayGreg() { return new Date().toISOString().slice(0,10); }

function toHijri(dateStr) {
  if (!dateStr) return '';
  try {
    const [y, m, d] = dateStr.split('-').map(Number);
    const date = new Date(Date.UTC(y, m - 1, d, 12, 0, 0));
    return new Intl.DateTimeFormat('ar-SA-u-ca-islamic-umalqura', {
      year: 'numeric', month: 'long', day: 'numeric', timeZone: 'Asia/Riyadh'
    }).format(date);
  } catch(e) { return dateStr; }
}

function arabicToWestern(str) {
  return String(str).replace(/[٠١٢٣٤٥٦٧٨٩]/g, d => d.charCodeAt(0) - 1632);
}

function toHijriParts(dateStr) {
  if (!dateStr) return null;
  try {
    const [y, m, d] = dateStr.split('-').map(Number);
    if (isNaN(y) || isNaN(m) || isNaN(d)) return null;
    const date = new Date(Date.UTC(y, m - 1, d, 12, 0, 0));
    const f = new Intl.DateTimeFormat('en-u-ca-islamic-umalqura', {
      year:'numeric', month:'numeric', day:'numeric', timeZone:'Asia/Riyadh'
    });
    const parts = f.formatToParts(date);
    const MONTHS = ['محرم','صفر','ربيع الأول','ربيع الثاني','جمادى الأولى','جمادى الثانية','رجب','شعبان','رمضان','شوال','ذو القعدة','ذو الحجة'];
    const hm = parseInt(arabicToWestern(parts.find(p=>p.type==='month').value));
    const hy = parseInt(arabicToWestern(parts.find(p=>p.type==='year').value));
    const hd = parseInt(arabicToWestern(parts.find(p=>p.type==='day').value));
    if (isNaN(hy) || isNaN(hm) || isNaN(hd)) return null;
    return { y: hy, m: hm, d: hd, monthLabel: MONTHS[hm-1] || ('شهر '+hm) };
  } catch(e) { return null; }
}

function toHijriMonthKey(dateStr) {
  const h = toHijriParts(dateStr);
  if (!h) return null;
  return { key:`${h.y}-${String(h.m).padStart(2,'0')}`, label: h.monthLabel, year: h.y, month: h.m };
}

function hijriToGregorian(hy, hm, hd) {
  // تقدير أولي عبر الصيغة الرياضية (Julian Day)
  const jd = Math.floor((11*hy+3)/30) + 354*hy + 30*hm - Math.floor((hm-1)/2) + hd + 1948440 - 385;
  let l = jd + 68569;
  const n = Math.floor(4*l/146097);
  l = l - Math.floor((146097*n+3)/4);
  const i = Math.floor(4000*(l+1)/1461001);
  l = l - Math.floor(1461*i/4) + 31;
  const j = Math.floor(80*l/2447);
  const gd0 = l - Math.floor(2447*j/80);
  l = Math.floor(j/11);
  const gm0 = j + 2 - 12*l;
  const gy0 = 100*(n-49) + i + l;
  // نصحّح بالمطابقة مع Intl في نطاق ±3 أيام (الظهر UTC لتجنب مشاكل التوقيت)
  for (let offset = -3; offset <= 3; offset++) {
    const ts = Date.UTC(gy0, gm0-1, gd0+offset, 12, 0, 0);
    const candidate = new Date(ts);
    const gy = candidate.getUTCFullYear();
    const gm = candidate.getUTCMonth() + 1;
    const gd = candidate.getUTCDate();
    const dateStr = `${gy}-${String(gm).padStart(2,'0')}-${String(gd).padStart(2,'0')}`;
    const parts = toHijriParts(dateStr);
    if (parts && parts.y === hy && parts.m === hm && parts.d === hd) return dateStr;
  }
  // fallback بالتقدير الرياضي
  return `${gy0}-${String(gm0).padStart(2,'0')}-${String(gd0).padStart(2,'0')}`;
}

function todayHijriParts() {
  const h = toHijriParts(todayGreg());
  return h || {y:1446, m:1, d:1};
}

function daysFrom(d) {
  if (!d) return '';
  const [y,m,day] = d.split('-').map(Number);
  const target = new Date(y, m-1, day);
  const today  = new Date(); today.setHours(0,0,0,0);
  const diff   = Math.round((target - today) / 86400000);
  return diff > 0 ? `بعد ${diff} يوم` : diff === 0 ? 'اليوم' : `منذ ${Math.abs(diff)} يوم`;
}

function getOcc(id)       { return db.occasions.find(o=>o.id===id); }
function getMembers(oid)  { return db.members.filter(m=>m.occId===oid); }
function getPayments(oid) { return db.payments.filter(p=>p.occId===oid); }
function getExpenses(oid) { return db.expenses.filter(e=>e.occId===oid); }
function getMemberPaid(mid, oid) {
  return db.payments.filter(p=>p.memberId===mid&&p.occId===oid).reduce((s,p)=>s+p.amount,0);
}
function getMemberStatus(m, oid) {
  const paid = getMemberPaid(m.id, oid);
  return paid<=0 ? 'unpaid' : paid>=m.required ? 'paid' : 'partial';
}
function getTotalFamilyIncome() { return db.incomeEntries.reduce((s,e)=>s+e.amount,0); }
function getTotalExpenses()     { return db.expenses.reduce((s,e)=>s+e.amount,0); }

// ══ NAV ══
function switchNav(nav) {
  currentNav = nav;
  ['Main','Overview','Income','Expense'].forEach(n=>{
    document.getElementById('nav'+n).classList.toggle('active', n.toLowerCase()===nav);
  });
  document.getElementById('overviewView').style.display  = nav==='overview'  ? 'block' : 'none';
  document.getElementById('incomeView').style.display    = nav==='income'    ? 'block' : 'none';
  document.getElementById('expenseView').style.display   = nav==='expense'   ? 'block' : 'none';
  document.getElementById('occasionView').style.display  = nav==='main' && currentOccId ? 'block' : 'none';
  document.getElementById('emptyState').style.display    = nav==='main' && !currentOccId ? 'flex' : 'none';
  if (nav==='overview') renderOverview();
  if (nav==='income')   { initIncomeForm(); renderIncomePage(); }
  if (nav==='expense')  renderExpensePage();
}

// ══ SIDEBAR ══
function renderSidebar() {
  const list = document.getElementById('occasionList');
  if (!db.occasions.length) {
    list.innerHTML = '<div style="padding:.5rem 1rem;font-size:12px;opacity:.5">لا توجد مناسبات بعد</div>';
    return;
  }
  list.innerHTML = db.occasions.map(o => `
    <div class="occasion-item${o.id===currentOccId?' active':''}" onclick="openOccasion(${o.id})">
      <div class="occ-icon">${o.icon}</div>
      <div class="occ-info">
        <div class="occ-name">${o.name}</div>
        <div class="occ-date">${o.date ? toHijri(o.date) : 'بدون تاريخ'}</div>
      </div>
      <button class="occ-del" onclick="event.stopPropagation();deleteOccasion(${o.id})">
        <i class="ti ti-trash" style="pointer-events:none;font-size:12px"></i> حذف
      </button>
    </div>`).join('');
}

// ══ OCCASION CRUD ══
const OCC_MONTH_NAMES = ['محرم','صفر','ربيع الأول','ربيع الثاني','جمادى الأولى','جمادى الثانية','رجب','شعبان','رمضان','شوال','ذو القعدة','ذو الحجة'];

function initOccHijriFields() {
  const sel = document.getElementById('occHM');
  if (sel && !sel.options.length) {
    sel.innerHTML = OCC_MONTH_NAMES.map((n,i)=>`<option value="${i+1}">${i+1} - ${n}</option>`).join('');
  }
  // ربط الحقول الهجرية لتحديث الحقل المخفي والمعاينة تلقائياً
  ['occHD','occHM','occHY'].forEach(id=>{
    const el = document.getElementById(id);
    if (el && !el._hijriListenerAdded) {
      el.addEventListener('change', syncOccHijriToGreg);
      el.addEventListener('input',  syncOccHijriToGreg);
      el._hijriListenerAdded = true;
    }
  });
}

function syncOccHijriToGreg() {
  const hdRaw = document.getElementById('occHD').value.trim();
  const hm    = parseInt(document.getElementById('occHM').value);
  const hyRaw = document.getElementById('occHY').value.trim();
  const preview = document.getElementById('occDatePreview');
  if (!hdRaw || !hyRaw || !hm) { document.getElementById('occDate').value=''; if(preview) preview.textContent=''; return; }
  const hd = parseInt(hdRaw), hy = parseInt(hyRaw);
  if (isNaN(hd)||isNaN(hy)||hd<1||hd>30||hm<1||hm>12||hy<1300) {
    document.getElementById('occDate').value='';
    if(preview) preview.textContent='تاريخ غير صحيح';
    return;
  }
  const greg = hijriToGregorian(hy, hm, hd);
  document.getElementById('occDate').value = greg;
  if(preview) preview.textContent = '📅 ' + toHijri(greg);
}

function fillOccHijriFromGreg(gregStr) {
  // تعبئة الحقول الهجرية من تاريخ ميلادي مخزّن (عند التعديل)
  if (!gregStr) { ['occHD','occHY'].forEach(id=>document.getElementById(id).value=''); return; }
  const h = toHijriParts(gregStr);
  if (!h) return;
  document.getElementById('occHD').value = h.d;
  document.getElementById('occHM').value = h.m;
  document.getElementById('occHY').value = h.y;
  syncOccHijriToGreg();
}

function openAddOccasion() {
  editingOccId = null;
  document.getElementById('modalTitle').textContent = 'إضافة مناسبة جديدة';
  document.getElementById('modalSaveBtn').innerHTML = '<i class="ti ti-plus"></i> إضافة';
  document.getElementById('occName').value = '';
  document.getElementById('occDate').value = '';
  document.getElementById('occIcon').value = '💍';
  document.getElementById('occNote').value = '';
  initOccHijriFields();
  // تعبئة اليوم الهجري الحالي كافتراضي
  const hToday = todayHijriParts();
  document.getElementById('occHD').value = hToday.d;
  document.getElementById('occHM').value = hToday.m;
  document.getElementById('occHY').value = hToday.y;
  syncOccHijriToGreg();
  document.getElementById('occasionModal').style.display = 'flex';
  setTimeout(()=>document.getElementById('occName').focus(), 100);
}
function editOccasion() {
  const occ = getOcc(currentOccId); if (!occ) return;
  editingOccId = currentOccId;
  document.getElementById('modalTitle').textContent = 'تعديل المناسبة';
  document.getElementById('modalSaveBtn').innerHTML = '<i class="ti ti-check"></i> حفظ التعديل';
  document.getElementById('occName').value = occ.name;
  document.getElementById('occIcon').value = occ.icon || '💍';
  document.getElementById('occNote').value = occ.note || '';
  initOccHijriFields();
  fillOccHijriFromGreg(occ.date || '');
  document.getElementById('occasionModal').style.display = 'flex';
}
function saveOccasion() {
  const name = document.getElementById('occName').value.trim();
  if (!name) { document.getElementById('occName').focus(); return; }
  const data = { name, date: document.getElementById('occDate').value, icon: document.getElementById('occIcon').value, note: document.getElementById('occNote').value.trim() };
  if (editingOccId) { Object.assign(getOcc(editingOccId), data); }
  else { const occ = { id: Date.now(), ...data }; db.occasions.unshift(occ); currentOccId = occ.id; }
  saveDB(); closeOccasionModal(); renderSidebar(); renderOccasion();
  if (currentNav==='overview') renderOverview();
}
function deleteOccasion(id) {
  if (!confirm('حذف المناسبة وجميع بياناتها؟')) return;
  db.occasions = db.occasions.filter(o=>o.id!==id);
  db.members   = db.members.filter(m=>m.occId!==id);
  db.payments  = db.payments.filter(p=>p.occId!==id);
  db.expenses  = db.expenses.filter(e=>e.occId!==id);
  if (currentOccId===id) currentOccId = db.occasions.length ? db.occasions[0].id : null;
  saveDB(); renderSidebar(); renderOccasion();
  if (currentNav==='overview') renderOverview();
  if (currentNav==='expense')  renderExpensePage();
}
function deleteCurrentOccasion() { if (currentOccId) deleteOccasion(currentOccId); }
function openOccasion(id) { currentOccId = id; switchNav('main'); renderSidebar(); renderOccasion(); }
function closeOccasionModal() { document.getElementById('occasionModal').style.display='none'; }

// ══ MEMBERS ══
function addMember() {
  const name   = document.getElementById('memberName').value.trim();
  const amount = parseFloat(document.getElementById('memberAmount').value);
  if (!name || !amount || amount<=0) return;
  if (db.members.find(m=>m.occId===currentOccId&&m.name===name)) { alert('الاسم موجود'); return; }
  db.members.push({ id: Date.now(), occId: currentOccId, name, required: amount });
  document.getElementById('memberName').value='';
  document.getElementById('memberAmount').value='';
  saveDB(); renderOccasion();
  // بعد إضافة العضو، نضع اسمه تلقائياً في قائمة تسجيل الدفعة
  setTimeout(()=>{
    const sel = document.getElementById('payMember');
    const newMember = db.members.find(m=>m.occId===currentOccId&&m.name===name);
    if (sel && newMember) {
      sel.value = newMember.id;
      // نضع المبلغ المطلوب تلقائياً
      document.getElementById('payAmount').value = amount;
      document.getElementById('payAmount').focus();
    }
  }, 50);
}
function removeMember(id) {
  if (!confirm('حذف العضو وجميع دفعاته؟')) return;
  db.members  = db.members.filter(m=>m.id!==id);
  db.payments = db.payments.filter(p=>p.memberId!==id);
  saveDB(); renderOccasion();
}

// ══ PAYMENTS ══
function addPayment() {
  const sel      = document.getElementById('payMember');
  const memberId = parseInt(sel.value);
  const amount   = parseFloat(document.getElementById('payAmount').value);
  const note     = document.getElementById('payNote').value.trim();
  // التاريخ = تاريخ المناسبة إن وُجد، وإلا اليوم
  const occ  = getOcc(currentOccId);
  const date = (occ && occ.date) ? occ.date : todayGreg();
  if (!memberId || !amount || amount<=0) return;
  const member = db.members.find(m=>m.id===memberId); if (!member) return;
  const paid = getMemberPaid(memberId, currentOccId);
  if (paid+amount > member.required) { alert(`يتجاوز المطلوب! المتبقي: ${(member.required-paid).toLocaleString('ar-SA')} ر.س`); return; }
  const payId  = Date.now();
  const expId  = payId + 1; // معرّف فريد للمصروف التلقائي المرتبط
  db.payments.push({ id: payId, occId: currentOccId, memberId, amount, note, date, autoExpId: expId });
  // مصروف تلقائي مرتبط بالدفعة
  const expNote = `دفعة ${member.name}${note ? ' — ' + note : ''}`;
  db.expenses.push({ id: expId, occId: currentOccId, amount, note: expNote, date, autoFromPayment: true });
  document.getElementById('payAmount').value='';
  document.getElementById('payNote').value='';
  saveDB(); renderOccasion();
}
function removePayment(id) {
  const pay = db.payments.find(p=>p.id===id);
  // إذا كان للدفعة مصروف تلقائي، احذفه معها
  if (pay && pay.autoExpId) db.expenses = db.expenses.filter(e=>e.id!==pay.autoExpId);
  db.payments = db.payments.filter(p=>p.id!==id);
  saveDB(); renderOccasion();
}
function clearPayments() {
  if (!confirm('مسح جميع المدفوعات في هذه المناسبة؟')) return;
  // احذف المصروفات التلقائية المرتبطة بهذه المناسبة
  const autoExpIds = db.payments.filter(p=>p.occId===currentOccId && p.autoExpId).map(p=>p.autoExpId);
  db.expenses = db.expenses.filter(e=>!autoExpIds.includes(e.id));
  db.payments = db.payments.filter(p=>p.occId!==currentOccId);
  saveDB(); renderOccasion();
}

// ══ EXPENSES ══
function openExpModal(occId) {
  expModalOccId = occId;
  const occ = getOcc(occId);
  document.getElementById('expOccName').value = occ ? `${occ.icon} ${occ.name}` : '';
  document.getElementById('expAmount').value = '';
  document.getElementById('expNote').value = '';
  document.getElementById('expModal').style.display = 'flex';
  setTimeout(()=>document.getElementById('expAmount').focus(), 100);
}
function closeExpModal() { document.getElementById('expModal').style.display='none'; }
function saveExp() {
  const amount = parseFloat(document.getElementById('expAmount').value);
  const note   = document.getElementById('expNote').value.trim();
  // التاريخ = تاريخ المناسبة إن وُجد، وإلا اليوم
  const occ  = getOcc(expModalOccId);
  const date = (occ && occ.date) ? occ.date : todayGreg();
  if (!amount || amount<=0) { alert('أدخل المبلغ'); return; }
  db.expenses.push({ id: Date.now(), occId: expModalOccId, amount, note, date });
  saveDB(); closeExpModal();
  if (currentNav==='expense') renderExpensePage();
}
function removeExpense(id) {
  db.expenses = db.expenses.filter(e=>e.id!==id);
  saveDB();
  if (currentNav==='expense') renderExpensePage();
}

// ══ INCOME ENTRIES ══
function addIncomeEntry() {
  const amount = parseFloat(document.getElementById('incAmountInput').value);
  const note   = document.getElementById('incNoteInput').value.trim();
  const source = document.getElementById('incSourceInput').value.trim() || 'غير محدد';
  if (!amount || amount<=0) { alert('أدخل المبلغ'); return; }
  const hToday = todayHijriParts();
  const hyRaw  = document.getElementById('incHY').value.trim();
  const hdRaw  = document.getElementById('incHD').value.trim();
  const hy = hyRaw ? parseInt(hyRaw) : hToday.y;
  const hm = parseInt(document.getElementById('incHM').value);
  const hd = hdRaw ? parseInt(hdRaw) : hToday.d;
  if (!hy || !hm || !hd || hd<1 || hd>30 || hm<1 || hm>12 || hy<1300) { alert('أدخل تاريخاً هجرياً صحيحاً'); return; }
  const date = hijriToGregorian(hy, hm, hd);
  db.incomeEntries.push({ id: Date.now(), amount, note, date, source });
  document.getElementById('incAmountInput').value='';
  document.getElementById('incNoteInput').value='';
  document.getElementById('incSourceInput').value='';
  saveDB(); renderIncomePage();
}
function removeIncomeEntry(id) {
  db.incomeEntries = db.incomeEntries.filter(e=>e.id!==id);
  saveDB(); renderIncomePage();
}

// ══ فلتر الإيرادات ══
function incSelectYear(y) {
  incSelectedYear  = y;
  incSelectedMonth = null;
  renderIncomePage();
}
function incSelectMonth(m) {
  incSelectedMonth = (incSelectedMonth === m) ? null : m;
  renderIncomePage();
}

// ══ RENDER INCOME PAGE ══
const MONTH_NAMES_INC = ['محرم','صفر','ربيع الأول','ربيع الثاني','جمادى الأولى','جمادى الثانية','رجب','شعبان','رمضان','شوال','ذو القعدة','ذو الحجة'];

function buildIncomeYearMap() {
  const yearMap = {};
  db.incomeEntries.forEach(e => {
    const h = toHijriParts(e.date);
    if (!h) return;
    if (!yearMap[h.y]) yearMap[h.y] = {};
    if (!yearMap[h.y][h.m]) yearMap[h.y][h.m] = { label: h.monthLabel, entries: [] };
    yearMap[h.y][h.m].entries.push(e);
  });
  return yearMap;
}

function renderIncomePage() {
  const content = document.getElementById('incomeContent');
  const yearMap = buildIncomeYearMap();
  const years   = Object.keys(yearMap).map(Number).sort((a,b)=>a-b);

  if (incSelectedYear === null && years.length) incSelectedYear = years[years.length-1];
  if (incSelectedYear && incSelectedYear!==0 && years.length && !years.includes(incSelectedYear)) {
    incSelectedYear = years[years.length-1];
  }

  let yearBtnsHtml = '';
  if (years.length) {
    yearBtnsHtml = years.map(y => {
      const yTotal = Object.values(yearMap[y]).reduce((s,md)=>s+md.entries.reduce((ss,e)=>ss+e.amount,0),0);
      const active = incSelectedYear === y;
      return `<button class="year-pill${active?' active':''}" onclick="incSelectYear(${y})">
        <span>${y} هـ</span>
        <span style="font-size:11px;opacity:.75;float:left">${yTotal.toLocaleString('ar-SA')}</span>
      </button>`;
    }).join('') +
    `<button class="year-pill${incSelectedYear===0?' active':''}" onclick="incSelectYear(0)">كل السنوات</button>`;
  } else {
    yearBtnsHtml = '<div style="font-size:12px;color:var(--text-muted)">لا توجد سنوات بعد</div>';
  }

  let monthBtnsHtml = '';
  if (incSelectedYear && incSelectedYear !== 0 && yearMap[incSelectedYear]) {
    const months = Object.keys(yearMap[incSelectedYear]).map(Number).sort((a,b)=>a-b);
    if (months.length) {
      const allActive = !incSelectedMonth;
      monthBtnsHtml = `<div class="month-pills">
        <button class="month-pill${allActive?' active':''}" onclick="incSelectMonth(null)">كل الأشهر</button>
        ${months.map(mn => {
          const md = yearMap[incSelectedYear][mn];
          const mTotal = md.entries.reduce((s,e)=>s+e.amount,0);
          const active = incSelectedMonth === mn;
          return `<button class="month-pill${active?' active':''}" onclick="incSelectMonth(${mn})">
            ${MONTH_NAMES_INC[mn-1]}
            <span style="font-size:11px;opacity:.75"> ${mTotal.toLocaleString('ar-SA')}</span>
          </button>`;
        }).join('')}
      </div>`;
    }
  } else if (!incSelectedYear || incSelectedYear === 0) {
    monthBtnsHtml = '<div style="font-size:12px;color:var(--text-muted);padding:.25rem 0">اختر سنة لتصفية الأشهر</div>';
  }

  let shownEntries = [];
  if (incSelectedYear && incSelectedYear !== 0 && incSelectedMonth && yearMap[incSelectedYear]?.[incSelectedMonth]) {
    shownEntries = yearMap[incSelectedYear][incSelectedMonth].entries;
  } else if (incSelectedYear && incSelectedYear !== 0 && yearMap[incSelectedYear]) {
    Object.values(yearMap[incSelectedYear]).forEach(md => shownEntries.push(...md.entries));
  } else {
    shownEntries = [...db.incomeEntries];
  }
  shownEntries = [...shownEntries].sort((a,b)=>b.date.localeCompare(a.date));

  const tableTitle = incSelectedMonth && incSelectedYear && incSelectedYear!==0
    ? `إيرادات ${MONTH_NAMES_INC[incSelectedMonth-1]} ${incSelectedYear} هـ`
    : (incSelectedYear && incSelectedYear!==0 ? `إيرادات سنة ${incSelectedYear} هـ` : 'جميع الإيرادات');

  const shownTotal = shownEntries.reduce((s,e)=>s+e.amount,0);

  const tableHtml = shownEntries.length
    ? `<div style="overflow-x:auto"><table>
        <thead><tr><th>#</th><th>الاسم / المصدر</th><th>المبلغ</th><th>التاريخ (هجري)</th><th>ملاحظة</th><th></th></tr></thead>
        <tbody>${shownEntries.map((e,i)=>`<tr>
          <td>${i+1}</td>
          <td><strong>${e.source||'—'}</strong></td>
          <td style="color:var(--success);font-weight:700">${fmt(e.amount)}</td>
          <td>${toHijri(e.date)}</td>
          <td>${e.note||'—'}</td>
          <td><button class="delete-btn" onclick="removeIncomeEntry(${e.id})"><i class="ti ti-trash"></i></button></td>
        </tr>`).join('')}</tbody>
      </table></div>`
    : '<div class="empty">لا توجد إيرادات في هذه الفترة</div>';

  const totalIncome  = getTotalFamilyIncome();
  const totalExpense = getTotalExpenses();
  const balance      = totalIncome - totalExpense;

  content.innerHTML = `
    <div class="inc-filter-box">
      <div style="font-size:13px;font-weight:600;margin-bottom:.75rem;color:var(--text);display:flex;align-items:center;gap:6px"><i class="ti ti-filter" style="color:var(--text-muted)"></i> تصفية حسب السنة والشهر الهجري</div>
      <div class="inc-filter-inner">
        <div class="inc-year-col">
          <div class="inc-filter-label">السنة</div>
          ${yearBtnsHtml}
        </div>
        ${monthBtnsHtml ? `<div class="inc-month-col">
          <div class="inc-filter-label">الشهر</div>
          ${monthBtnsHtml}
        </div>` : ''}
      </div>
    </div>

    <div class="section" style="margin-bottom:1.1rem">
      <div class="section-header">
        <h3><i class="ti ti-list"></i> ${tableTitle}</h3>
        <span style="font-size:12px;color:var(--text-muted)">${shownEntries.length} سجل · ${fmt(shownTotal)}</span>
      </div>
      ${tableHtml}
    </div>

    <div style="background:white;border-radius:var(--radius);border:1px solid var(--border);overflow:hidden;margin-bottom:1.25rem;">
      <div style="padding:.85rem 1.1rem;background:var(--success-light);display:flex;justify-content:space-between;align-items:center;">
        <span style="font-size:13px;font-weight:600;color:#065F46"><i class="ti ti-calculator"></i> إجمالي الإيرادات الكلي</span>
        <span style="font-size:20px;font-weight:700;color:#065F46">${fmt(totalIncome)}</span>
      </div>
      <div style="padding:.85rem 1.1rem;background:var(--danger-light);display:flex;justify-content:space-between;align-items:center;border-top:1px solid var(--border);">
        <span style="font-size:13px;font-weight:600;color:#991B1B"><i class="ti ti-minus"></i> إجمالي المصروفات</span>
        <span style="font-size:20px;font-weight:700;color:#991B1B">− ${fmt(totalExpense)}</span>
      </div>
      <div style="padding:1rem 1.1rem;background:${balance>=0?'#ECFDF5':'#FEF2F2'};display:flex;justify-content:space-between;align-items:center;border-top:2px solid ${balance>=0?'#059669':'#DC2626'};">
        <span style="font-size:14px;font-weight:700;color:${balance>=0?'#065F46':'#991B1B'}">💰 المبلغ المتبقي في الصندوق</span>
        <span style="font-size:24px;font-weight:700;color:${balance>=0?'#059669':'#DC2626'}">${fmt(balance)}</span>
      </div>
    </div>`;
}

// ══ RENDER OCCASION ══
function renderOccasion() {
  const ev = document.getElementById('occasionView');
  const es = document.getElementById('emptyState');
  if (currentNav !== 'main') return;
  if (!currentOccId || !getOcc(currentOccId)) { ev.style.display='none'; es.style.display='flex'; return; }
  ev.style.display='block'; es.style.display='none';
  const occ     = getOcc(currentOccId);
  const members = getMembers(currentOccId);
  const payments= getPayments(currentOccId);
  document.getElementById('viewTitle').textContent     = `${occ.icon} ${occ.name}`;
  document.getElementById('viewDate').textContent      = occ.date ? toHijri(occ.date) : 'بدون تاريخ';
  document.getElementById('viewDateCount').textContent = occ.date ? daysFrom(occ.date) : '';
  const nd = document.getElementById('noteDisplay');
  if (occ.note) { nd.style.display='block'; document.getElementById('noteText').textContent=occ.note; }
  else nd.style.display='none';
  const totalReq  = members.reduce((s,m)=>s+m.required, 0);
  const totalPaid = members.reduce((s,m)=>s+getMemberPaid(m.id,currentOccId), 0);
  document.getElementById('statTotal').textContent   = fmt(totalReq);
  document.getElementById('statPaid').textContent    = fmt(totalPaid);
  document.getElementById('statUnpaid').textContent  = fmt(totalReq - totalPaid);
  document.getElementById('statMembers').textContent = members.length;
  document.getElementById('membersList').innerHTML = members.length
    ? members.map(m=>`<div class="member-row">
        <div class="avatar">${initials(m.name)}</div>
        <div class="member-info"><div class="member-name">${m.name}</div><div class="member-sub">المطلوب: ${fmt(m.required)}</div></div>
        <button class="delete-btn btn-sm" onclick="removeMember(${m.id})"><i class="ti ti-trash"></i></button>
      </div>`).join('')
    : '<div class="empty">لم تُضف أعضاء بعد</div>';
  const sel  = document.getElementById('payMember');
  const prev = sel.value;
  sel.innerHTML = '<option value="">-- اختر --</option>' +
    members.map(m=>`<option value="${m.id}">${m.name} (متبقي: ${fmt(m.required-getMemberPaid(m.id,currentOccId))})</option>`).join('');
  sel.value = prev;
  const paidM  = members.filter(m=>getMemberStatus(m,currentOccId)==='paid');
  const partM  = members.filter(m=>getMemberStatus(m,currentOccId)==='partial');
  const unpaidM= members.filter(m=>getMemberStatus(m,currentOccId)==='unpaid');
  document.getElementById('paidCount').textContent  = `${paidM.length} من ${members.length}`;
  document.getElementById('unpaidCount').textContent= `${unpaidM.length+partM.length} من ${members.length}`;
  const memberCard = m => {
    const paid = getMemberPaid(m.id, currentOccId);
    const pct  = m.required>0 ? Math.round(paid/m.required*100) : 0;
    const st   = getMemberStatus(m, currentOccId);
    const bg   = st==='paid'?'var(--success-light)':st==='partial'?'var(--gold-light)':'var(--danger-light)';
    const tc   = st==='paid'?'#065F46':st==='partial'?'#92400E':'#991B1B';
    return `<div class="member-row">
      <div class="avatar" style="background:${bg};color:${tc}">${initials(m.name)}</div>
      <div class="member-info">
        <div style="display:flex;align-items:center;gap:7px">
          <span class="member-name">${m.name}</span>
          <span class="badge badge-${st==='paid'?'paid':st==='partial'?'partial':'unpaid'}">${st==='paid'?'دفع كاملاً':st==='partial'?'جزئي':'لم يدفع'}</span>
        </div>
        <div class="member-sub">${fmt(paid)} من ${fmt(m.required)} — ${pct}%</div>
      </div>
    </div>`;
  };
  document.getElementById('paidList').innerHTML   = paidM.length ? paidM.map(memberCard).join('') : '<div class="empty">لا يوجد بعد</div>';
  document.getElementById('unpaidList').innerHTML = [...partM,...unpaidM].length ? [...partM,...unpaidM].map(memberCard).join('') : '<div class="empty">الجميع دفعوا </div>';
  document.getElementById('memberProgress').innerHTML = members.length
    ? members.map(m=>{
        const paid=getMemberPaid(m.id,currentOccId);
        const pct=m.required>0?Math.round(paid/m.required*100):0;
        const st=getMemberStatus(m,currentOccId);
        const clr=st==='paid'?'#059669':st==='partial'?'#D97706':'#DC2626';
        return `<div style="margin-bottom:.65rem">
          <div style="display:flex;justify-content:space-between;font-size:12px;margin-bottom:3px"><span>${m.name}</span><span style="color:${clr}">${pct}%</span></div>
          <div class="progress-bar-wrap"><div class="progress-bar" style="width:${pct}%;background:${clr}"></div></div>
        </div>`;
      }).join('')
    : '<div class="empty">لا أعضاء</div>';
  const tbody = document.getElementById('paymentsTable');
  if (!payments.length) {
    tbody.innerHTML = '<tr><td colspan="7" class="empty">لا توجد مدفوعات بعد</td></tr>';
  } else {
    tbody.innerHTML = payments.map((p,i)=>{
      const m   = db.members.find(mb=>mb.id===p.memberId);
      const paid= m ? getMemberPaid(m.id,currentOccId) : 0;
      const st  = m && m.required>0 && paid>=m.required ? 'paid' : paid>0 ? 'partial' : 'unpaid';
      return `<tr>
        <td>${i+1}</td><td>${m?m.name:'—'}</td><td>${fmt(p.amount)}</td>
        <td>${toHijri(p.date)}</td><td>${p.note||'—'}</td>
        <td><span class="badge badge-${st}">${st==='paid'?'مكتمل':st==='partial'?'المبلغ غير مكتمل':'معلق'}</span></td>
        <td><button class="delete-btn" onclick="removePayment(${p.id})"><i class="ti ti-trash"></i></button></td>
      </tr>`;
    }).join('');
  }
  if (donutChart) { donutChart.destroy(); donutChart=null; }
  const ctx = document.getElementById('donutChart').getContext('2d');
  donutChart = new Chart(ctx,{
    type:'doughnut',
    data:{ labels:['مدفوع','متبقي'], datasets:[{data:[totalPaid,Math.max(0,totalReq-totalPaid)],backgroundColor:['#059669','#E5E7EB'],borderWidth:0}] },
    options:{ plugins:{legend:{display:false},tooltip:{callbacks:{label:i=>fmt(i.raw)}}}, cutout:'72%', responsive:true, maintainAspectRatio:false }
  });
  document.getElementById('chartLegend').innerHTML =
    `<span>🟢 مدفوع: ${fmt(totalPaid)}</span><span>⚪ متبقي: ${fmt(Math.max(0,totalReq-totalPaid))}</span>`;
}

// ══ RENDER OVERVIEW ══
function renderOverview() {
  const content = document.getElementById('overviewContent');
  if (!db.occasions.length) { content.innerHTML='<div class="empty-state"><i class="ti ti-calendar-event"></i><p>لا توجد مناسبات بعد</p></div>'; return; }
  content.innerHTML = db.occasions.map(occ=>{
    const members  = getMembers(occ.id);
    const totalReq = members.reduce((s,m)=>s+m.required,0);
    const totalPaid= members.reduce((s,m)=>s+getMemberPaid(m.id,occ.id),0);
    const pct      = totalReq>0 ? Math.round(totalPaid/totalReq*100) : 0;
    const paidM    = members.filter(m=>getMemberStatus(m,occ.id)==='paid');
    const partM    = members.filter(m=>getMemberStatus(m,occ.id)==='partial');
    const unpaidM  = members.filter(m=>getMemberStatus(m,occ.id)==='unpaid');
    const personHtml = m => {
      const paid=getMemberPaid(m.id,occ.id);
      const st=getMemberStatus(m,occ.id);
      const bg=st==='paid'?'var(--success-light)':st==='partial'?'var(--gold-light)':'var(--danger-light)';
      const tc=st==='paid'?'#065F46':st==='partial'?'#92400E':'#991B1B';
      return `<div class="occ-person">
        <div class="sm-avatar" style="background:${bg};color:${tc}">${initials(m.name)}</div>
        <div><div style="font-size:13px;font-weight:500">${m.name}</div><div style="font-size:11px;color:var(--text-muted)">${fmt(paid)} / ${fmt(m.required)}</div></div>
      </div>`;
    };
    return `<div class="occ-card">
      <div class="occ-card-header">
        <div class="occ-card-title">${occ.icon} ${occ.name}</div>
        <div class="occ-card-meta">${occ.date?toHijri(occ.date):'بدون تاريخ'} · ${members.length} أعضاء · ${pct}% مكتمل</div>
      </div>
      <div class="occ-card-body">
        <div class="occ-col">
          <div class="occ-col-title paid-title"><i class="ti ti-check-circle"></i> دفعوا (${paidM.length})</div>
          ${paidM.length ? paidM.map(personHtml).join('') : '<div style="font-size:12px;color:var(--text-muted)">لا يوجد بعد</div>'}
        </div>
        <div class="occ-col">
          <div class="occ-col-title unpaid-title"><i class="ti ti-clock"></i> لم يدفعوا (${unpaidM.length+partM.length})</div>
          ${[...partM,...unpaidM].length ? [...partM,...unpaidM].map(personHtml).join('') : '<div style="font-size:12px;color:var(--text-muted)">الجميع دفعوا </div>'}
        </div>
      </div>
      <div class="occ-card-footer">
        <span>${fmt(totalPaid)} من ${fmt(totalReq)}</span>
        <div class="prog-mini"><div class="prog-mini-fill" style="width:${pct}%"></div></div>
        <span>${pct}%</span>
      </div>
    </div>`;
  }).join('');
}

// ══ RENDER EXPENSE PAGE ══
function renderExpensePage() {
  const content = document.getElementById('expenseContent');
  if (!db.occasions.length) { content.innerHTML='<div class="empty-state"><i class="ti ti-arrow-bar-down"></i><p>أضف مناسبات أولاً لتظهر المصروفات</p></div>'; return; }
  const allExp  = db.expenses;
  const monthMap= {};
  allExp.forEach(e=>{
    const h = toHijriMonthKey(e.date); if (!h) return;
    if (!monthMap[h.key]) monthMap[h.key]={label:h.label,year:h.year,month:h.month,total:0};
    monthMap[h.key].total += e.amount;
  });
  const months = Object.values(monthMap).sort((a,b)=>a.year!==b.year?a.year-b.year:a.month-b.month);
  const maxM   = Math.max(...months.map(m=>m.total),1);
  const chartHtml = months.length
    ? `<div class="hijri-chart-wrap"><div style="display:flex;gap:4px;align-items:flex-end;height:100px;min-width:max-content;">
        ${months.map(m=>{const h=Math.max(Math.round(m.total/maxM*88),3);return `<div class="h-bar-col">
          <div class="h-bar-val" style="color:var(--danger)">${m.total.toLocaleString('ar-SA')}</div>
          <div class="h-bar exp" style="height:${h}px;width:38px;border-radius:5px 5px 0 0"></div>
          <div class="h-bar-lbl">${m.label}</div></div>`;}).join('')}
      </div></div>`
    : '<div style="padding:1rem;font-size:12px;color:var(--text-muted);text-align:center">لا توجد مصروفات بعد</div>';
  const totalIncome  = getTotalFamilyIncome();
  const totalExpense = getTotalExpenses();
  const balance      = totalIncome - totalExpense;
  let html = `
    <div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(160px,1fr));gap:10px;margin-bottom:1.25rem;">
      <div class="stat-card" style="border-right:4px solid var(--success)"><div class="label">إجمالي إيرادات العائلة</div><div class="value" style="color:var(--success)">${fmt(totalIncome)}</div></div>
      <div class="stat-card" style="border-right:4px solid var(--danger)"><div class="label">إجمالي المصروفات</div><div class="value" style="color:var(--danger)">${fmt(totalExpense)}</div></div>
      <div class="stat-card" style="border-right:4px solid ${balance>=0?'var(--primary)':'var(--danger)'}"><div class="label">💰 الرصيد المتبقي في الصندوق</div><div class="value" style="color:${balance>=0?'var(--primary)':'var(--danger)'}">${fmt(balance)}</div></div>
    </div>
    <div class="${balance>=0?'balance-box pos':'balance-box neg'}" style="margin-bottom:1.25rem">
      <div>
        <div class="bl-lbl">💰 المتبقي من الصندوق بعد المصروفات</div>
        <div style="font-size:11px;opacity:.75;margin-top:2px">إيرادات العائلة ${fmt(totalIncome)} — إجمالي المصروفات ${fmt(totalExpense)}</div>
      </div>
      <div class="bl-val">${fmt(balance)}</div>
    </div>
    <div class="section" style="margin-bottom:1.25rem">
      <div class="section-header"><h3><i class="ti ti-chart-bar"></i> إجمالي المصروفات شهرياً (هجري)</h3></div>
      ${chartHtml}
      <div class="fin-total-row" style="background:var(--danger-light);border-top:2px solid #FECACA;">
        <span style="color:#991B1B;display:flex;align-items:center;gap:6px"><i class="ti ti-calculator"></i> إجمالي المصروفات الكلية</span>
        <span style="color:#991B1B;font-size:20px">${fmt(totalExpense)}</span>
      </div>
    </div>`;
  db.occasions.forEach(occ=>{
    const expenses = getExpenses(occ.id);
    const totalExp = expenses.reduce((s,e)=>s+e.amount,0);
    const rowsHtml = expenses.length
      ? expenses.map((e,i)=>`<tr>
          <td>${i+1}</td>
          <td>${occ.icon} ${occ.name}</td>
          <td>${toHijri(e.date)}</td>
          <td style="color:var(--danger);font-weight:600">${fmt(e.amount)}</td>
          <td>${e.note||'—'} ${e.autoFromPayment ? '<span style="font-size:10px;background:#DBEAFE;color:#1E40AF;padding:1px 6px;border-radius:10px;margin-right:3px">تم دفع مصروف المناسبه</span>' : ''}</td>
          <td>${e.autoFromPayment
            ? `<span style="font-size:11px;color:var(--text-muted);padding:3px 6px" title="يُحذف تلقائياً مع الدفعة"><i class="ti ti-link"></i></span>`
            : `<button class="delete-btn" onclick="removeExpense(${e.id})"><i class="ti ti-trash"></i></button>`}
          </td>
        </tr>`).join('')
      : '<tr><td colspan="6" class="empty">لا توجد مصروفات لهذه المناسبة</td></tr>';
    html += `<div class="fin-occ-block">
      <div class="fin-occ-header">
        <h3>${occ.icon} ${occ.name}</h3>
        <div style="display:flex;align-items:center;gap:8px">
          <span style="font-size:12px;color:var(--text-muted)">${occ.date?toHijri(occ.date):'بدون تاريخ'}</span>
          <button class="btn btn-danger btn-sm" onclick="openExpModal(${occ.id})"><i class="ti ti-plus"></i> إضافة مصروف</button>
        </div>
      </div>
      <div style="overflow-x:auto"><table>
        <thead><tr><th>#</th><th>المناسبة</th><th>التاريخ (هجري)</th><th>المبلغ</th><th>الملاحظات</th><th></th></tr></thead>
        <tbody>${rowsHtml}</tbody>
      </table></div>
      <div class="fin-total-row" style="background:var(--danger-light)">
        <span style="color:#991B1B"><i class="ti ti-calculator"></i> إجمالي مصروفات المناسبة</span>
        <span style="color:#991B1B">${fmt(totalExp)}</span>
      </div>
    </div>`;
  });
  content.innerHTML = html;
}

// ══ INIT ══
function initIncomeForm() {
  const MONTH_NAMES_INIT = ['محرم','صفر','ربيع الأول','ربيع الثاني','جمادى الأولى','جمادى الثانية','رجب','شعبان','رمضان','شوال','ذو القعدة','ذو الحجة'];
  const hToday = todayHijriParts();
  const sel = document.getElementById('incHM');
  if (sel && !sel.options.length) {
    sel.innerHTML = MONTH_NAMES_INIT.map((n,i)=>`<option value="${i+1}"${(i+1)===hToday.m?' selected':''}>${i+1} - ${n}</option>`).join('');
  }
  const hyEl = document.getElementById('incHY');
  if (hyEl && !hyEl.value) hyEl.placeholder = String(hToday.y);
  const hdEl = document.getElementById('incHD');
  if (hdEl && !hdEl.value) hdEl.placeholder = String(hToday.d);
}

renderSidebar();
if (db.occasions.length) { currentOccId = db.occasions[0].id; renderOccasion(); }
else { document.getElementById('emptyState').style.display = 'flex'; }
</script>
</body>
</html>
