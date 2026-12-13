
<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>ระบบยืมอุปกรณ์กีฬา</title>

  <style>
    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      padding: 20px;
      font-family: Arial, sans-serif;
      background: #f3f6fb;
      color: #243047;
    }

    .container {
      max-width: 1100px;
      margin: auto;
    }

    header {
      background: #ffffff;
      padding: 22px;
      border-radius: 14px;
      margin-bottom: 20px;
      box-shadow: 0 2px 10px #0000000d;
    }

    h1 {
      margin: 0 0 8px;
      font-size: 25px;
      color: #2457a6;
    }

    .subtitle {
      color: #718096;
      font-size: 14px;
    }

    .toolbar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      margin-bottom: 15px;
      flex-wrap: wrap;
    }

    .count {
      font-size: 15px;
      font-weight: bold;
    }

    button {
      border: none;
      background: #2864c5;
      color: white;
      padding: 11px 18px;
      border-radius: 8px;
      cursor: pointer;
      font-size: 14px;
    }

    button:hover {
      background: #194d9e;
    }

    button:disabled {
      opacity: 0.6;
      cursor: wait;
    }

    .error {
      display: none;
      background: #fff0f0;
      color: #b42318;
      border: 1px solid #f5b7b1;
      border-radius: 10px;
      padding: 14px;
      margin-bottom: 15px;
      overflow-wrap: anywhere;
      font-size: 14px;
    }

    /* แท็บ */
    .tabs {
      display: flex;
      gap: 8px;
      margin-bottom: 15px;
      border-bottom: 2px solid #e4eaf3;
    }

    .tab-btn {
      background: transparent;
      color: #718096;
      border-radius: 8px 8px 0 0;
      padding: 12px 22px;
      margin-bottom: -2px;
      border-bottom: 3px solid transparent;
    }

    .tab-btn:hover {
      background: #edf3fc;
      color: #2457a6;
    }

    .tab-btn.active {
      color: #2457a6;
      background: #edf3fc;
      border-bottom: 3px solid #2864c5;
      font-weight: bold;
    }

    .tab-panel {
      display: none;
    }

    .tab-panel.active {
      display: block;
    }

    /* ฟอร์มค้นหา */
    .search-card {
      background: white;
      border-radius: 12px;
      padding: 20px;
      margin-bottom: 15px;
      box-shadow: 0 2px 10px #0000000d;
    }

    .search-card h2 {
      margin: 0 0 16px;
      color: #2457a6;
      font-size: 19px;
    }

    .search-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 14px;
    }

    .search-group label {
      display: block;
      margin-bottom: 7px;
      font-size: 14px;
      font-weight: bold;
    }

    .search-group input {
      width: 100%;
      padding: 12px;
      border: 1px solid #cbd5e1;
      border-radius: 8px;
      font-size: 15px;
      outline: none;
    }

    .search-group input:focus {
      border-color: #2864c5;
    }

    .search-note {
      font-size: 12px;
      color: #718096;
      margin-top: 12px;
    }

    .table-card {
      background: white;
      border-radius: 12px;
      padding: 12px;
      box-shadow: 0 2px 10px #0000000d;
      width: 100%;
    }

    .table-wrapper {
      width: 100%;
      overflow-x: auto;
      -webkit-overflow-scrolling: touch;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 14px;
      table-layout: fixed;
      min-width: 850px;
    }

    th, td {
      padding: 13px 10px;
      text-align: left;
      border-bottom: 1px solid #edf0f5;
      overflow-wrap: anywhere;
      word-break: break-word;
    }

    th {
      background: #edf3fc;
      color: #2457a6;
      font-weight: bold;
    }

    tr:hover td {
      background: #f8faff;
    }

    th:nth-child(1), td:nth-child(1) {
      width: 6%;
    }

    th:nth-child(2), td:nth-child(2) {
      width: 16%;
    }

    th:nth-child(3), td:nth-child(3) {
      width: 15%;
    }

    th:nth-child(4), td:nth-child(4) {
      width: 12%;
    }

    th:nth-child(5), td:nth-child(5) {
      width: 23%;
    }

    th:nth-child(6), td:nth-child(6) {
      width: 28%;
    }

    .status {
      display: inline-block;
      padding: 5px 9px;
      border-radius: 20px;
      background: #e8f1ff;
      color: #2457a6;
      font-size: 12px;
    }

    .action-buttons {
      display: flex;
      gap: 5px;
      flex-wrap: wrap;
    }

    .action-buttons button {
      padding: 7px 9px;
      font-size: 12px;
    }

    .edit-btn {
      background: #2864c5;
    }

    .return-btn {
      background: #15945b;
    }

    .return-btn:hover {
      background: #107546;
    }

    .delete-btn {
      background: #dc3545;
    }

    .delete-btn:hover {
      background: #b52a37;
    }

    .loading, .empty {
      text-align: center;
      padding: 30px;
      color: #718096;
    }

    .footer {
      text-align: center;
      color: #8993a4;
      font-size: 12px;
      margin-top: 18px;
    }

    /* ฟอร์มแก้ไข */
    .modal {
      display: none;
      position: fixed;
      z-index: 1000;
      inset: 0;
      background: #00000080;
      justify-content: center;
      align-items: center;
      padding: 15px;
    }

    .modal-content {
      background: white;
      padding: 24px;
      border-radius: 14px;
      width: 100%;
      max-width: 420px;
      box-shadow: 0 4px 20px #00000030;
    }

    .modal-content h2 {
      margin-top: 0;
      color: #2457a6;
    }

    .form-group {
      margin-bottom: 15px;
    }

    .form-group label {
      display: block;
      margin-bottom: 6px;
      font-weight: bold;
      font-size: 14px;
    }

    .form-group input,
    .form-group select {
      width: 100%;
      padding: 11px;
      border: 1px solid #ccd4e0;
      border-radius: 8px;
      font-size: 15px;
    }

    .modal-buttons {
      display: flex;
      gap: 10px;
      margin-top: 20px;
    }

    .modal-buttons button {
      flex: 1;
    }

    .cancel-btn {
      background: #8993a4;
    }

    .cancel-btn:hover {
      background: #687386;
    }

    @media (max-width: 700px) {
      body {
        padding: 12px;
      }

      h1 {
        font-size: 21px;
      }

      .table-card {
        padding: 6px;
      }

      table {
        font-size: 12px;
      }

      th, td {
        padding: 10px 5px;
      }

      .search-grid {
        grid-template-columns: 1fr;
      }
    }
  </style>
</head>

<body>

  <div class="container">

    <header>
      <h1>ระบบยืมอุปกรณ์กีฬา</h1>
      <div class="subtitle">
        รายการอุปกรณ์ทั้งหมดจากฐานข้อมูล Supabase
      </div>
    </header>

    <!-- เมนูแท็บ -->
    <div class="tabs">
      <button class="tab-btn active" id="listTab"
        onclick="switchTab('list')">
        รายการทั้งหมด
      </button>

      <button class="tab-btn" id="searchTab"
        onclick="switchTab('search')">
        ค้นหา
      </button>
    </div>

    <!-- แท็บรายการทั้งหมด -->
    <div class="tab-panel active" id="listPanel">

      <div class="toolbar">
        <div class="count" id="count">
          จำนวนรายการ: 0
        </div>

        <button id="refreshBtn" onclick="loadData()">
          ↻ รีเฟรชข้อมูล
        </button>
      </div>

    </div>

    <!-- แท็บค้นหา -->
    <div class="tab-panel" id="searchPanel">

      <div class="search-card">

        <h2>ค้นหารายการยืมอุปกรณ์</h2>

        <div class="search-grid">

          <div class="search-group">
            <label for="searchItem">ชื่ออุปกรณ์</label>
            <input type="text" id="searchItem"
              placeholder="ค้นหาชื่ออุปกรณ์">
          </div>

          <div class="search-group">
            <label for="searchBorrower">ชื่อผู้ยืม</label>
            <input type="text" id="searchBorrower"
              placeholder="ค้นหาชื่อผู้ยืม">
          </div>

          <div class="search-group">
            <label for="searchStatus">สถานะ</label>
            <input type="text" id="searchStatus"
              placeholder="ค้นหาสถานะ">
          </div>

          <div class="search-group">
            <label for="searchDateFrom">ตั้งแต่วันที่</label>
            <input type="date" id="searchDateFrom">
          </div>

          <div class="search-group">
            <label for="searchDateTo">ถึงวันที่</label>
            <input type="date" id="searchDateTo">
          </div>

        </div>

        <div class="search-note">
          เว้นช่องที่ไม่ต้องการค้นหาไว้ได้ ระบบจะข้ามเงื่อนไขนั้น
          ค้นหาอัตโนมัติหลังหยุดพิมพ์ 0.3 วินาที
        </div>

        <div style="margin-top:15px">
          <button type="button" onclick="clearSearch()">
            ล้างการค้นหา
          </button>
        </div>

      </div>

      <div class="toolbar">
        <div class="count" id="searchCount">
          จำนวนที่พบ: 0 รายการ
        </div>
      </div>

    </div>

    <div class="error" id="errorBox">
      <strong>เกิดข้อผิดพลาด!</strong>
      <div id="errorMessage"></div>
    </div>

    <!-- ตารางใช้ร่วมกันทั้งสองแท็บ -->
    <div class="table-card">
      <div class="table-wrapper">

        <table>
          <thead>
            <tr>
              <th>ID</th>
              <th>อุปกรณ์</th>
              <th>ผู้ยืม</th>
              <th>สถานะ</th>
              <th>วันที่สร้าง</th>
              <th>จัดการ</th>
            </tr>
          </thead>

          <tbody id="borrowList">
            <tr>
              <td colspan="6" class="loading">
                กำลังโหลดข้อมูล...
              </td>
            </tr>
          </tbody>

        </table>

      </div>
    </div>

    <div class="footer">
      Borrow Equipment System
    </div>

  </div>

  <!-- ฟอร์มแก้ไข -->
  <div class="modal" id="editModal">
    <div class="modal-content">

      <h2>แก้ไขข้อมูลการยืม</h2>

      <form id="editForm">

        <input type="hidden" id="editId">

        <div class="form-group">
          <label for="editItem">อุปกรณ์</label>
          <input typ
