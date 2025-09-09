<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Hotel Management System</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
            overflow-x: hidden;
        }

        .container {
            max-width: 1400px;
            margin: 0 auto;
            background: white;
            border-radius: 20px;
            box-shadow: 0 20px 40px rgba(0,0,0,0.1);
            overflow: hidden;
        }

        .header {
            background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
            color: white;
            padding: 20px 30px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .header-info {
            text-align: left;
        }

        .header h1 {
            font-size: 24px;
            margin-bottom: 5px;
        }

        .header .user-info {
            font-size: 14px;
            opacity: 0.9;
        }

        .logout-btn {
            background: rgba(255, 255, 255, 0.2);
            color: white;
            border: 1px solid rgba(255, 255, 255, 0.3);
            padding: 10px 20px;
            border-radius: 25px;
            cursor: pointer;
            transition: all 0.3s;
        }

        .logout-btn:hover {
            background: rgba(255, 255, 255, 0.3);
        }

        .login-screen {
            padding: 50px;
            text-align: center;
            max-width: 400px;
            margin: 0 auto;
        }

        .form-group {
            margin-bottom: 20px;
            text-align: left;
        }

        .form-group label {
            display: block;
            margin-bottom: 8px;
            color: #333;
            font-weight: 600;
        }

        .form-group input, .form-group select, .form-group textarea {
            width: 100%;
            padding: 12px 15px;
            border: 2px solid #e1e5e9;
            border-radius: 10px;
            font-size: 14px;
            transition: border-color 0.3s;
        }

        .form-group input:focus, .form-group select:focus, .form-group textarea:focus {
            outline: none;
            border-color: #4facfe;
        }
        
        .chat-input-group {
            display: flex;
            gap: 10px;
            margin-top: 20px;
        }
        
        .chat-input-group input {
            flex-grow: 1;
        }

        .btn {
            padding: 12px 24px;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            font-size: 14px;
            font-weight: 600;
            transition: all 0.3s;
        }

        .btn-primary {
            background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
            color: white;
        }

        .btn-success {
            background: #2ecc71;
            color: white;
        }

        .btn-warning {
            background: #f39c12;
            color: white;
        }

        .btn-danger {
            background: #e74c3c;
            color: white;
        }

        .btn-secondary {
            background: #95a5a6;
            color: white;
        }
        
        .btn-info {
            background: #3498db;
            color: white;
        }

        .btn:hover {
            transform: translateY(-2px);
            opacity: 0.9;
        }

        .tabs {
            display: flex;
            background: #f8f9fa;
            border-bottom: 2px solid #e9ecef;
        }

        .tab {
            flex: 1;
            padding: 15px 20px;
            text-align: center;
            cursor: pointer;
            transition: all 0.3s;
            border-bottom: 3px solid transparent;
            font-weight: 600;
        }

        .tab.active {
            background: white;
            border-bottom-color: #4facfe;
            color: #4facfe;
        }

        .tab:hover {
            background: #e9ecef;
        }

        .content {
            padding: 30px;
        }

        .screen {
            display: none;
        }

        .screen.active {
            display: block;
        }

        .room-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
            gap: 20px;
        }

        .room-card {
            background: white;
            border-radius: 15px;
            padding: 20px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            border-left: 5px solid;
            transition: transform 0.2s, box-shadow 0.2s;
            cursor: pointer;
        }
        
        .room-card .room-actions .btn {
            cursor: pointer;
        }

        .room-card:hover:not(.no-hover) {
            transform: translateY(-2px);
            box-shadow: 0 8px 25px rgba(0,0,0,0.15);
        }
        
        .room-card.no-hover {
            cursor: default;
        }
        
        .room-card.maintenance-request {
            border-left-color: #9b59b6;
        }
        
        .room-card.maintenance-request.priority-low { border-left-color: #2ecc71; }
        .room-card.maintenance-request.priority-medium { border-left-color: #f39c12; }
        .room-card.maintenance-request.priority-high { border-left-color: #e74c3c; }

        .room-card.vacant-clean { border-left-color: #2ecc71; }
        .room-card.vacant-dirty { border-left-color: #f39c12; }
        .room-card.occupied-clean { border-left-color: #3498db; }
        .room-card.occupied-dirty { border-left-color: #e74c3c; }
        .room-card.out-of-order { border-left-color: #95a5a6; }
        .room-card.maintenance { border-left-color: #9b59b6; }

        .room-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 15px;
        }

        .room-number {
            font-size: 24px;
            font-weight: bold;
            color: #333;
        }

        .room-status {
            padding: 5px 12px;
            border-radius: 20px;
            font-size: 12px;
            font-weight: 600;
            text-transform: uppercase;
        }

        .status-vacant-clean { background: #d5f4e6; color: #2ecc71; }
        .status-vacant-dirty { background: #fdeaa7; color: #f39c12; }
        .status-occupied-clean { background: #d6eaf8; color: #3498db; }
        .status-occupied-dirty { background: #fadbd8; color: #e74c3c; }
        .status-out-of-order { background: #d5dbdb; color: #95a5a6; }
        .status-maintenance { background: #e8d5f2; color: #9b59b6; }
        .status-pending { background: #d5dbdb; color: #95a5a6; }
        .status-assigned { background: #d6eaf8; color: #3498db; }
        .status-in-progress { background: #fdeaa7; color: #f39c12; }
        .status-completed { background: #d5f4e6; color: #2ecc71; }


        .room-info {
            margin-bottom: 15px;
        }

        .room-info div {
            margin-bottom: 8px;
            font-size: 14px;
            color: #666;
        }

        .room-info strong {
            color: #333;
        }

        .room-actions {
            display: flex;
            gap: 10px;
            flex-wrap: wrap;
        }

        .room-actions .btn {
            flex: 1;
            min-width: 80px;
            font-size: 12px;
            padding: 8px 12px;
        }

        .stats {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
            margin-bottom: 30px;
        }

        .stat-card {
            background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
            color: white;
            padding: 25px;
            border-radius: 15px;
            text-align: center;
            cursor: pointer;
            transition: transform 0.2s, box-shadow 0.2s;
        }

        .stat-card:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 25px rgba(0,0,0,0.15);
        }

        .stat-number {
            font-size: 36px;
            font-weight: bold;
            margin-bottom: 10px;
        }

        .stat-label {
            font-size: 14px;
            opacity: 0.9;
        }

        .filters {
            display: flex;
            gap: 20px;
            margin-bottom: 30px;
            flex-wrap: wrap;
            align-items: center;
        }

        .filter-group {
            display: flex;
            flex-direction: column;
            gap: 5px;
        }

        .filter-group label {
            font-size: 14px;
            color: #666;
            font-weight: 600;
        }

        .staff-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 20px;
        }
        
        .staff-department-section {
            margin-bottom: 30px;
        }
        
        .staff-department-section h4 {
            font-size: 20px;
            color: #333;
            border-bottom: 2px solid #ddd;
            padding-bottom: 10px;
            margin-bottom: 15px;
        }

        .staff-card {
            background: #f8f9fa;
            padding: 20px;
            border-radius: 15px;
            border-left: 5px solid #4facfe;
        }

        .staff-name {
            font-size: 18px;
            font-weight: bold;
            color: #333;
            margin-bottom: 10px;
        }

        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.5);
            z-index: 1000;
        }

        .modal.active {
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .modal-content {
            background: white;
            padding: 30px;
            border-radius: 20px;
            max-width: 500px;
            width: 90%;
            max-height: 80vh;
            overflow-y: auto;
        }

        .modal-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
        }

        .close-btn {
            background: none;
            border: none;
            font-size: 24px;
            cursor: pointer;
            color: #999;
        }
        
        .timeline {
            margin-top: 20px;
            padding-left: 20px;
            border-left: 2px solid #ddd;
        }
        
        .timeline-item {
            position: relative;
            padding-bottom: 20px;
        }
        
        .timeline-item:before {
            content: '';
            position: absolute;
            left: -27px;
            top: 0;
            width: 12px;
            height: 12px;
            border-radius: 50%;
            background: #4facfe;
            border: 2px solid white;
        }
        
        .timeline-date {
            font-size: 12px;
            color: #999;
        }
        
        .chat-container {
            height: 60vh;
            display: flex;
            flex-direction: column;
            background: #f8f9fa;
            border-radius: 15px;
            padding: 20px;
        }
        
        .chat-box {
            flex-grow: 1;
            overflow-y: auto;
            border-bottom: 1px solid #e9ecef;
            padding-bottom: 15px;
            margin-bottom: 15px;
        }
        
        .chat-message {
            margin-bottom: 10px;
        }
        
        .chat-message strong {
            color: #4facfe;
        }
        
        .chat-message .timestamp {
            font-size: 10px;
            color: #999;
            margin-left: 8px;
        }
        
        .chat-message p {
            background: #e9f0f9;
            padding: 8px 12px;
            border-radius: 15px;
            display: inline-block;
            margin-top: 4px;
        }

        @media (max-width: 768px) {
            .header {
                flex-direction: column;
                align-items: flex-start;
                gap: 10px;
                padding: 15px;
            }
            .header h1 {
                font-size: 20px;
            }
            .logout-btn {
                width: 100%;
                text-align: center;
            }
            .tabs {
                overflow-x: auto;
                white-space: nowrap;
            }
            .tab {
                flex: none;
            }
            .filters {
                flex-direction: column;
                align-items: stretch;
            }
            
            .room-grid {
                grid-template-columns: 1fr;
            }
            
            .stats {
                grid-template-columns: repeat(2, 1fr);
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <div id="loginScreen" class="screen active">
            <div class="login-screen">
                <div style="background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%); color: white; padding: 40px; border-radius: 20px; margin-bottom: 40px;">
                    <h1>Hotel Management System</h1>
                    <p>Integrated Solution for All Departments</p>
                </div>
                
                <div class="form-group">
                    <label for="username">Username</label>
                    <input type="text" id="username" placeholder="Enter your username">
                </div>
                <div class="form-group">
                    <label for="password">Password</label>
                    <input type="password" id="password" placeholder="Enter your password">
                </div>
                <button class="btn btn-primary" onclick="login()" style="width: 100%;">Login</button>
            </div>
        </div>

        <div id="mainScreen" class="screen">
            <div class="header">
                <div class="header-info">
                    <h1 id="systemTitle">Hotel Management System</h1>
                    <div class="user-info">
                        <span id="welcomeUser">Welcome!</span> | 
                        <span id="userDepartment">Department</span> | 
                        <span id="userRole">Role</span>
                    </div>
                </div>
                <button class="logout-btn" onclick="logout()">Logout</button>
            </div>

            <div class="tabs" id="mainTabs">
                </div>

            <div class="content">
                <div id="roomsScreen" class="screen active">
                    <div class="filters">
                        <div class="filter-group">
                            <label>Floor</label>
                            <select id="floorFilter" onchange="filterRooms()">
                                <option value="">All</option>
                            </select>
                        </div>
                        <div class="filter-group">
                            <label>Room Type</label>
                            <select id="typeFilter" onchange="filterRooms()">
                                <option value="">All</option>
                            </select>
                        </div>
                    </div>

                    <div class="stats">
                        <div class="stat-card" onclick="filterRooms('total')">
                            <div class="stat-number" id="totalRooms">0</div>
                            <div class="stat-label">Total Rooms</div>
                        </div>
                        <div class="stat-card" onclick="filterRooms('vacant-clean')">
                            <div class="stat-number" id="availableRooms">0</div>
                            <div class="stat-label">Available Rooms</div>
                        </div>
                        <div class="stat-card" onclick="filterRooms('vacant-dirty')">
                            <div class="stat-number" id="dirtyRooms">0</div>
                            <div class="stat-label">Pending Cleaning</div>
                        </div>
                        <div class="stat-card" onclick="filterRooms('out-of-order,maintenance')">
                            <div class="stat-number" id="maintenanceRooms">0</div>
                            <div class="stat-label">Maintenance/OOO</div>
                        </div>
                    </div>

                    <div id="roomGrid" class="room-grid">
                        </div>
                </div>

                <div id="staffScreen" class="screen">
                    <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 30px;">
                        <h3>Staff Management</h3>
                        <button class="btn btn-success" onclick="showAddStaffModal()">+ Add New Staff</button>
                    </div>
                    
                    <div id="staffGrid" class="staff-grid">
                        </div>
                </div>

                <div id="roomManagementScreen" class="screen">
                    <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 30px;">
                        <h3>Room Management</h3>
                        <button class="btn btn-success" onclick="showAddRoomModal()">+ Add New Room</button>
                    </div>
                    
                    <div id="managementRoomGrid" class="room-grid">
                        </div>
                </div>

                <div id="maintenanceScreen" class="screen">
                    <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 30px;">
                        <h3>Maintenance Requests</h3>
                        <button class="btn btn-primary" onclick="showMaintenanceModal()" id="newMaintenanceBtn">+ New Maintenance Request</button>
                    </div>
                    
                    <div id="maintenanceList" class="room-grid">
                        </div>
                </div>
                
                <div id="chatScreen" class="screen">
                    <div style="margin-bottom: 20px;">
                        <h3>Common Chat Channel</h3>
                    </div>
                    <div class="chat-container">
                        <div id="chatBox" class="chat-box">
                            </div>
                        <div class="chat-input-group">
                            <input type="text" id="chatMessage" placeholder="Type your message...">
                            <button class="btn btn-primary" onclick="sendMessage()">Send</button>
                        </div>
                    </div>
                </div>

                <div id="reportsScreen" class="screen">
                    <h3>Reports and Statistics</h3>
                    <div id="reportContent">
                        </div>
                </div>
            </div>
        </div>
    </div>

    <div id="staffModal" class="modal">
        <div class="modal-content">
            <div class="modal-header">
                <h3 id="staffModalTitle">Add New Staff</h3>
                <button class="close-btn" onclick="closeStaffModal()">&times;</button>
            </div>
            <div class="form-group">
                <label>Employee Number</label>
                <input type="text" id="staffNumber" placeholder="Ex: EMP001">
            </div>
            <div class="form-group">
                <label>Full Name</label>
                <input type="text" id="staffName" placeholder="Staff full name">
            </div>
            <div class="form-group">
                <label>Department</label>
                <select id="staffDepartment">
                    <option value="housekeeping">Housekeeping</option>
                    <option value="maintenance">Maintenance</option>
                    <option value="front-office">Front Office</option>
                    <option value="management">Management</option>
                </select>
            </div>
            <div class="form-group">
                <label>Role</label>
                <select id="staffRole">
                    <option value="staff">Staff</option>
                    <option value="supervisor">Supervisor</option>
                    <option value="manager">Manager</option>
                </select>
            </div>
            <div class="form-group">
                <label>Username</label>
                <input type="text" id="staffUsername" placeholder="Username for login">
            </div>
            <div class="form-group">
                <label>Password</label>
                <input type="password" id="staffPassword" placeholder="Login password">
            </div>
            <div class="form-group">
                <label>Phone</label>
                <input type="text" id="staffPhone" placeholder="Phone number">
            </div>
            <button class="btn btn-success" id="saveStaffBtn" onclick="saveStaff()">Add Staff</button>
        </div>
    </div>

    <div id="roomModal" class="modal">
        <div class="modal-content">
            <div class="modal-header">
                <h3>Add New Room</h3>
                <button class="close-btn" onclick="closeRoomModal()">&times;</button>
            </div>
            <div class="form-group">
                <label>Room Number</label>
                <input type="text" id="newRoomNumber" placeholder="Ex: 101">
            </div>
            <div class="form-group">
                <label>Floor</label>
                <select id="newRoomFloor">
                    <option value="1">1st Floor</option>
                    <option value="2">2nd Floor</option>
                    <option value="3">3rd Floor</option>
                    <option value="4">4th Floor</option>
                    <option value="5">5th Floor</option>
                </select>
            </div>
            <div class="form-group">
                <label>Room Type</label>
                <select id="newRoomType">
                    <option value="standard">Standard</option>
                    <option value="deluxe">Deluxe</option>
                    <option value="suite">Suite</option>
                </select>
            </div>
            <div class="form-group">
                <label>Number of Beds</label>
                <select id="newRoomBeds">
                    <option value="1">1 Bed</option>
                    <option value="2">2 Beds</option>
                    <option value="3">3 Beds</option>
                </select>
            </div>
            <button class="btn btn-success" onclick="addRoom()" style="width: 100%;">Add Room</button>
        </div>
    </div>

    <div id="roomDetailModal" class="modal">
        <div class="modal-content">
            <div class="modal-header">
                <h3 id="detailModalTitle">Room Details</h3>
                <button class="close-btn" onclick="closeRoomDetailModal()">&times;</button>
            </div>
            <div id="roomDetailContent">
                </div>
        </div>
    </div>

    <div id="maintenanceModal" class="modal">
        <div class="modal-content">
            <div class="modal-header">
                <h3>Create Maintenance Request</h3>
                <button class="close-btn" onclick="closeMaintenanceModal()">&times;</button>
            </div>
            <div class="form-group">
                <label>Room Number</label>
                <select id="maintenanceRoom">
                    <option value="">Select a Room</option>
                </select>
            </div>
            <div class="form-group">
                <label>Maintenance Type</label>
                <select id="maintenanceType">
                    <option value="electrical">Electrical</option>
                    <option value="plumbing">Plumbing</option>
                    <option value="hvac">HVAC</option>
                    <option value="furniture">Furniture</option>
                    <option value="bathroom">Bathroom</option>
                    <option value="other">Other</option>
                </select>
            </div>
            <div class="form-group">
                <label>Priority</label>
                <select id="maintenancePriority">
                    <option value="low">Low</option>
                    <option value="medium">Medium</option>
                    <option value="high">High</option>
                </select>
            </div>
            <div class="form-group">
                <label>Description</label>
                <textarea id="maintenanceDescription" placeholder="Write maintenance details..."></textarea>
            </div>
            <button class="btn btn-primary" onclick="createMaintenanceRequest()" style="width: 100%;">Create Request</button>
        </div>
    </div>

    <div id="assignModal" class="modal">
        <div class="modal-content">
            <div class="modal-header">
                <h3>Assign Staff</h3>
                <button class="close-btn" onclick="closeAssignModal()">&times;</button>
            </div>
            <div class="form-group">
                <label>Select Staff</label>
                <select id="assignStaffSelect">
                    </select>
            </div>
            <button class="btn btn-primary" onclick="assignJob()" style="width: 100%;">Assign Job</button>
        </div>
    </div>

    <div id="completeModal" class="modal">
        <div class="modal-content">
            <div class="modal-header">
                <h3>Complete Job</h3>
                <button class="close-btn" onclick="closeCompleteModal()">&times;</button>
            </div>
            <div class="form-group">
                <label>Completion Note</label>
                <textarea id="completionNote" placeholder="Write notes on the work done (materials used, extra actions, etc.)"></textarea>
            </div>
            <button class="btn btn-success" id="completeButton" onclick="completeJobWithNote()" style="width: 100%;">Finish and Save Job</button>
        </div>
    </div>
    
    <script>
        // Global data structures
        let currentUser = null;
        let users = {};
        let rooms = {};
        let maintenanceRequests = {};
        let activityLog = [];
        let chatMessages = [];
        let currentRoomNumber = null;
        let currentMaintenanceId = null;
        let currentFilterStatus = '';
        let currentEditingStaff = null;

        // System initialization
        function initializeSystem() {
            createSampleData();
        }

        // Create sample data
        function createSampleData() {
            users['manager'] = { 
                password: 'manager123', 
                name: 'Hotel Manager', 
                department: 'management', 
                role: 'manager',
                empNumber: 'MGR001',
                phone: '555-0001'
            };
            users['hk001'] = { password: '123', name: 'Ayşe Temizlik', department: 'housekeeping', role: 'staff', empNumber: 'HK001', phone: '555-0101' };
            users['hk002'] = { password: '123', name: 'Fatma Temizlik', department: 'housekeeping', role: 'staff', empNumber: 'HK002', phone: '555-0102' };
            users['mt001'] = { password: '123', name: 'Mehmet Elektrikçi', department: 'maintenance', role: 'staff', empNumber: 'MT001', phone: '555-0201' };
            users['mt002'] = { password: '123', name: 'Ali Tesisatçı', department: 'maintenance', role: 'staff', empNumber: 'MT002', phone: '555-0202' };
            users['fo001'] = { password: '123', name: 'Zeynep Resepsiyon', department: 'front-office', role: 'staff', empNumber: 'FO001', phone: '555-0301' };
            
            for (let floor = 1; floor <= 3; floor++) {
                for (let room = 1; room <= 10; room++) {
                    let roomNumber = floor + String(room).padStart(2, '0');
                    let roomType = room <= 6 ? 'standard' : room <= 8 ? 'deluxe' : 'suite';
                    let statuses = ['vacant-clean', 'vacant-dirty', 'occupied-clean', 'occupied-dirty', 'out-of-order', 'maintenance'];
                    let randomStatus = statuses[Math.floor(Math.random() * statuses.length)];
                    
                    rooms[roomNumber] = {
                        number: roomNumber,
                        floor: floor,
                        type: roomType,
                        beds: room <= 6 ? 1 : 2,
                        status: randomStatus,
                        lastCleaned: new Date(Date.now() - Math.random() * 24 * 60 * 60 * 1000),
                        guestName: randomStatus.includes('occupied') ? getRandomGuestName() : null,
                        checkoutTime: randomStatus.includes('occupied') ? getRandomCheckoutTime() : null,
                        notes: '',
                        history: [{
                             timestamp: new Date(),
                             event: 'Room Created',
                             changedBy: 'System'
                         }]
                    };
                }
            }
        }

        function getRandomGuestName() {
            const names = ['John Smith', 'Jane Doe', 'Peter Jones', 'Mary Williams', 'David Brown', 'Susan Miller'];
            return names[Math.floor(Math.random() * names.length)];
        }

        function getRandomCheckoutTime() {
            const hours = [11, 12, 13, 14];
            return hours[Math.floor(Math.random() * hours.length)] + ':00';
        }

        // Login process
        function login() {
            const username = document.getElementById('username').value.toLowerCase();
            const password = document.getElementById('password').value;

            if (users[username] && users[username].password === password) {
                currentUser = { username, ...users[username] };
                showMainSystem();
            } else {
                alert('Incorrect username or password!');
            }
        }

        function showMainSystem() {
            document.getElementById('loginScreen').classList.remove('active');
            document.getElementById('mainScreen').classList.add('active');
            
            document.getElementById('welcomeUser').textContent = `Welcome, ${currentUser.name}!`;
            document.getElementById('userDepartment').textContent = getDepartmentText(currentUser.department);
            document.getElementById('userRole').textContent = getRoleText(currentUser.role);
            
            createTabs();
            
            // For maintenance staff, go directly to the maintenance screen
            if (currentUser.department === 'maintenance') {
                showScreen('maintenance');
            } else {
                showScreen('rooms');
            }
        }

        function getDepartmentText(dept) {
            const depts = {
                'management': 'Management',
                'housekeeping': 'Housekeeping',
                'maintenance': 'Maintenance',
                'front-office': 'Front Office'
            };
            return depts[dept] || dept;
        }

        function getRoleText(role) {
            const roles = {
                'manager': 'Manager',
                'supervisor': 'Supervisor',
                'staff': 'Staff'
            };
            return roles[role] || role;
        }

        function createTabs() {
            const tabsContainer = document.getElementById('mainTabs');
            let tabs = '';

            // Everyone sees these tabs
            tabs += '<div class="tab" onclick="showScreen(\'rooms\', event)">Room Status</div>';
            tabs += '<div class="tab" onclick="showScreen(\'maintenance\', event)">Maintenance Requests</div>';
            tabs += '<div class="tab" onclick="showScreen(\'chat\', event)">Chat</div>';
            tabs += '<div class="tab" onclick="showScreen(\'reports\', event)">Reports</div>';

            // Only management sees these
            if (currentUser.department === 'management') {
                tabs += '<div class="tab" onclick="showScreen(\'staff\', event)">Staff Management</div>';
                tabs += '<div class="tab" onclick="showScreen(\'roomManagement\', event)">Room Management</div>';
            }
            
            // Maintenance staff only see maintenance rooms, so we hide the other tabs
            if (currentUser.department === 'maintenance') {
                 tabs = `<div class="tab" onclick="showScreen('maintenance', event)">Maintenance Requests</div>`;
            }
            
            tabsContainer.innerHTML = tabs;
        }

        function showScreen(screenName, event) {
            document.querySelectorAll('.tab').forEach(tab => tab.classList.remove('active'));
            
            if (event) {
                 event.target.classList.add('active');
            } else {
                // For initial load, select the first tab
                const firstTab = document.querySelector('#mainTabs .tab');
                if (firstTab) firstTab.classList.add('active');
            }

            document.querySelectorAll('.content .screen').forEach(screen => screen.classList.remove('active'));
            
            switch(screenName) {
                case 'rooms':
                    document.getElementById('roomsScreen').classList.add('active');
                    currentFilterStatus = '';
                    filterRooms();
                    updateStats();
                    populateFilters();
                    break;
                case 'staff':
                    if (currentUser.department === 'management') {
                        document.getElementById('staffScreen').classList.add('active');
                        renderStaff();
                    }
                    break;
                case 'roomManagement':
                    if (currentUser.department === 'management') {
                        document.getElementById('roomManagementScreen').classList.add('active');
                        renderManagementRooms();
                    }
                    break;
                case 'maintenance':
                    document.getElementById('maintenanceScreen').classList.add('active');
                    renderMaintenance();
                    populateMaintenanceRooms();
                    break;
                case 'chat':
                    document.getElementById('chatScreen').classList.add('active');
                    renderChat();
                    break;
                case 'reports':
                    document.getElementById('reportsScreen').classList.add('active');
                    renderReports();
                    break;
            }
        }
        
        function populateFilters() {
            const floors = [...new Set(Object.values(rooms).map(room => room.floor))].sort();
            const floorFilter = document.getElementById('floorFilter');
            floorFilter.innerHTML = '<option value="">All</option>' + 
                floors.map(floor => `<option value="${floor}">${floor}nd Floor</option>`).join('');

            const types = [...new Set(Object.values(rooms).map(room => room.type))];
            const typeFilter = document.getElementById('typeFilter');
            typeFilter.innerHTML = '<option value="">All</option>' + 
                types.map(type => `<option value="${type}">${type.toUpperCase()}</option>`).join('');
        }

        function filterRooms(statusFilterValue) {
            if (statusFilterValue) {
                currentFilterStatus = statusFilterValue;
            }
            
            const roomGrid = document.getElementById('roomGrid');
            const floorFilter = document.getElementById('floorFilter').value;
            const typeFilter = document.getElementById('typeFilter').value;

            let filteredRooms = Object.values(rooms);
            
            // For maintenance staff, limit the room list to only rooms with maintenance requests
            if (currentUser.department === 'maintenance') {
                 filteredRooms = Object.values(maintenanceRequests).filter(req => req.status !== 'completed').map(req => rooms[req.roomNumber]);
                 // Remove stat cards and filters for maintenance staff
                 document.querySelector('.filters').style.display = 'none';
                 document.querySelector('.stats').style.display = 'none';
            } else {
                 document.querySelector('.filters').style.display = 'flex';
                 document.querySelector('.stats').style.display = 'grid';
                 if (currentFilterStatus && currentFilterStatus !== 'total') {
                     const statusValues = currentFilterStatus.split(',');
                     filteredRooms = filteredRooms.filter(room => statusValues.includes(room.status));
                 }
                 
                 if (floorFilter) {
                     filteredRooms = filteredRooms.filter(room => room.floor == floorFilter);
                 }
                 
                 if (typeFilter) {
                     filteredRooms = filteredRooms.filter(room => room.type === typeFilter);
                 }
            }


            roomGrid.innerHTML = filteredRooms.map(room => `
                <div class="room-card ${room.status}" onclick="showRoomDetailModal('${room.number}')">
                    <div class="room-header">
                        <div class="room-number">Room ${room.number}</div>
                        <div class="room-status status-${room.status}">
                            ${getStatusText(room.status)}
                        </div>
                    </div>
                    <div class="room-info">
                        <div><strong>Type:</strong> ${room.type.toUpperCase()}</div>
                        <div><strong>Floor:</strong> ${room.floor}</div>
                        <div><strong>Beds:</strong> ${room.beds}</div>
                        ${room.guestName ? `<div><strong>Guest:</strong> ${room.guestName}</div>` : ''}
                        ${room.checkoutTime ? `<div><strong>Last Check-out:</strong> ${room.checkoutTime}</div>` : ''}
                        <div><strong>Last Cleaned:</strong> ${room.lastCleaned.toLocaleDateString('en-US')}</div>
                        ${room.notes ? `<div><strong>Note:</strong> ${room.notes.slice(0, 30)}...</div>` : ''}
                    </div>
                    <div class="room-actions" onclick="event.stopPropagation();">
                        ${getRoomActionButtons(room)}
                    </div>
                </div>
            `).join('');
        }

        function getStatusText(status) {
            const statusTexts = {
                'vacant-clean': 'Vacant/Clean',
                'vacant-dirty': 'Vacant/Dirty', 
                'occupied-clean': 'Occupied/Clean',
                'occupied-dirty': 'Occupied/Dirty',
                'out-of-order': 'Out of Order',
                'maintenance': 'In Maintenance'
            };
            return statusTexts[status] || status;
        }

        function getRoomActionButtons(room) {
            const dept = currentUser.department;
            let buttons = '';
            
            if (dept === 'maintenance') {
                const activeMaint = Object.values(maintenanceRequests).find(req => req.roomNumber === room.number && req.status !== 'completed' && req.assignedTo === currentUser.username);
                if (activeMaint) {
                    buttons = `<button class="btn btn-success" onclick="showCompleteModal('${activeMaint.id}')">Complete Job</button>`;
                }
            }
            // Buttons for other roles
            else if (dept === 'housekeeping') {
                switch(room.status) {
                    case 'vacant-dirty':
                        buttons = `<button class="btn btn-success" onclick="changeRoomStatus('${room.number}', 'vacant-clean', event)">Clean</button>`;
                        break;
                    case 'occupied-dirty':
                        buttons = `<button class="btn btn-success" onclick="changeRoomStatus('${room.number}', 'occupied-clean', event)">Clean</button>`;
                        break;
                    case 'vacant-clean':
                    case 'occupied-clean':
                        buttons = `<button class="btn btn-warning" onclick="changeRoomStatus('${room.number}', '${room.status.replace('clean', 'dirty')}', event)">Mark as Dirty</button>`;
                        break;
                }
                buttons += `<button class="btn btn-secondary" onclick="showMaintenanceModalForRoom('${room.number}', event)">Request Maintenance</button>`;

            } 
            else if (dept === 'front-office') {
                if (room.status === 'vacant-clean') {
                    buttons = `<button class="btn btn-primary" onclick="checkInRoom('${room.number}', event)">Check-in</button>`;
                } else if (room.status === 'occupied-clean' || room.status === 'occupied-dirty') {
                    buttons = `<button class="btn btn-warning" onclick="checkOutRoom('${room.number}', event)">Check-out</button>`;
                }
                buttons += `<button class="btn btn-secondary" onclick="showMaintenanceModalForRoom('${room.number}', event)">Request Maintenance</button>`;
            }
            else if (dept === 'management') {
                buttons = getManagerButtons(room);
            }
            return buttons;
        }

        function getManagerButtons(room) {
            switch(room.status) {
                case 'vacant-dirty':
                    return `
                        <button class="btn btn-success" onclick="changeRoomStatus('${room.number}', 'vacant-clean', event)">Clean</button>
                        <button class="btn btn-danger" onclick="changeRoomStatus('${room.number}', 'out-of-order', event)">Out of Order</button>
                    `;
                case 'vacant-clean':
                    return `
                        <button class="btn btn-primary" onclick="checkInRoom('${room.number}', event)">Check-in</button>
                        <button class="btn btn-secondary" onclick="changeRoomStatus('${room.number}', 'maintenance', event)">In Maintenance</button>
                    `;
                case 'occupied-clean':
                case 'occupied-dirty':
                    return `
                        <button class="btn btn-warning" onclick="checkOutRoom('${room.number}', event)">Check-out</button>
                        ${room.status === 'occupied-dirty' ? `<button class="btn btn-success" onclick="changeRoomStatus('${room.number}', 'occupied-clean', event)">Clean</button>` : ''}
                    `;
                case 'out-of-order':
                case 'maintenance':
                    return `<button class="btn btn-success" onclick="changeRoomStatus('${room.number}', 'vacant-dirty', event)">Put into Service</button>`;
                default:
                    return '';
            }
        }

        function changeRoomStatus(roomNumber, newStatus, event) {
            if (event) {
                event.stopPropagation();
            }
            const room = rooms[roomNumber];
            const oldStatus = room.status;

            if (oldStatus === 'maintenance' && newStatus !== 'vacant-dirty' && currentUser.department !== 'management') {
                alert('This room is in maintenance. Please complete the maintenance request.');
                return;
            }
            
            room.history.push({
                timestamp: new Date(),
                status: newStatus,
                changedBy: currentUser.name,
                oldStatus: oldStatus
            });
            
            room.status = newStatus;
            
            if (newStatus.includes('clean')) {
                room.lastCleaned = new Date();
            }

            addActivity(`${currentUser.name}: Room ${roomNumber} status changed: ${getStatusText(oldStatus)} -> ${getStatusText(newStatus)}`);
            
            filterRooms();
            updateStats();
        }

        function checkInRoom(roomNumber, event) {
            event.stopPropagation();
            const guestName = prompt('Enter guest name:');
            if (guestName) {
                const room = rooms[roomNumber];
                room.status = 'occupied-clean';
                room.guestName = guestName;
                room.checkoutTime = null;
                
                room.history.push({
                    timestamp: new Date(),
                    event: 'Check-in',
                    guestName: guestName,
                    changedBy: currentUser.name
                });

                addActivity(`${currentUser.name}: Room ${roomNumber} checked in: ${guestName}`);
                filterRooms();
                updateStats();
            }
        }

        function checkOutRoom(roomNumber, event) {
            event.stopPropagation();
            if (confirm(`Do you want to check out room ${roomNumber}?`)) {
                const room = rooms[roomNumber];
                const guestName = room.guestName;
                room.status = 'vacant-dirty';
                
                room.history.push({
                    timestamp: new Date(),
                    event: 'Check-out',
                    guestName: guestName,
                    changedBy: currentUser.name
                });
                
                room.guestName = null;
                room.checkoutTime = new Date().toLocaleTimeString('en-US', {hour: '2-digit', minute: '2-digit'});
                
                addActivity(`${currentUser.name}: Room ${roomNumber} checked out`);
                filterRooms();
                updateStats();
            }
        }

        function showMaintenanceModalForRoom(roomNumber, event) {
            event.stopPropagation();
            document.getElementById('maintenanceRoom').value = roomNumber;
            showMaintenanceModal();
        }
        
        function updateStats() {
            const totalRooms = Object.keys(rooms).length;
            const availableRooms = Object.values(rooms).filter(room => room.status === 'vacant-clean').length;
            const dirtyRooms = Object.values(rooms).filter(room => room.status.includes('dirty')).length;
            const maintenanceRooms = Object.values(rooms).filter(room => room.status === 'maintenance' || room.status === 'out-of-order').length;

            document.getElementById('totalRooms').textContent = totalRooms;
            document.getElementById('availableRooms').textContent = availableRooms;
            document.getElementById('dirtyRooms').textContent = dirtyRooms;
            document.getElementById('maintenanceRooms').textContent = maintenanceRooms;
        }

        function renderStaff() {
            const staffGrid = document.getElementById('staffGrid');
            const departments = ['housekeeping', 'maintenance', 'front-office', 'management'];
            let staffHtml = '';

            departments.forEach(dept => {
                // Use Object.entries to get both username (key) and user object (value)
                const staffList = Object.entries(users).filter(([username, user]) => 
                    user.department === dept && username !== 'manager'
                );
                if (staffList.length > 0) {
                    staffHtml += `<div class="staff-department-section"><h4>${getDepartmentText(dept)}</h4><div class="staff-grid">`;
                    staffHtml += staffList.map(([username, user]) => `
                        <div class="staff-card">
                            <div class="staff-name">${user.name}</div>
                            <div style="color: #666; margin-bottom: 15px;">
                                <strong>Employee No:</strong> ${user.empNumber}<br>
                                <strong>Department:</strong> ${getDepartmentText(user.department)}<br>
                                <strong>Role:</strong> ${getRoleText(user.role)}<br>
                                <strong>Username:</strong> ${username}<br>
                                <strong>Phone:</strong> ${user.phone}
                            </div>
                            <div style="display: flex; gap: 10px;">
                                <button class="btn btn-warning" onclick="editStaff('${username}')">Edit</button>
                                <button class="btn btn-danger" onclick="deleteStaff('${username}')">Delete</button>
                            </div>
                        </div>
                    `).join('');
                    staffHtml += `</div></div>`;
                }
            });
            
            staffGrid.innerHTML = staffHtml;
        }

        function renderManagementRooms() {
            const managementRoomGrid = document.getElementById('managementRoomGrid');
            
            managementRoomGrid.innerHTML = Object.values(rooms).map(room => `
                <div class="room-card ${room.status}">
                    <div class="room-header">
                        <div class="room-number">Room ${room.number}</div>
                        <div class="room-status status-${room.status}">
                            ${getStatusText(room.status)}
                        </div>
                    </div>
                    <div class="room-info">
                        <div><strong>Type:</strong> ${room.type.toUpperCase()}</div>
                        <div><strong>Floor:</strong> ${room.floor}</div>
                        <div><strong>Beds:</strong> ${room.beds}</div>
                    </div>
                    <div class="room-actions">
                        <button class="btn btn-warning" onclick="editRoom('${room.number}')">Edit</button>
                        <button class="btn btn-danger" onclick="deleteRoom('${room.number}')">Delete</button>
                    </div>
                </div>
            `).join('');
        }

        function renderMaintenance() {
            const maintenanceList = document.getElementById('maintenanceList');
            let requests = Object.values(maintenanceRequests);
            
            // MANAGER VIEW: Show all pending or in-progress requests
            if (currentUser.department === 'management') {
                requests = requests.filter(req => req.status !== 'completed');
                document.getElementById('newMaintenanceBtn').style.display = 'block';
            }
            // MAINTENANCE STAFF VIEW: Show only assigned and pending ones.
            else if (currentUser.department === 'maintenance') {
                 requests = requests.filter(req => req.assignedTo === currentUser.username || (req.status === 'pending'));
                 document.getElementById('newMaintenanceBtn').style.display = 'none';
            } 
            // OTHER ROLES: Show their own pending requests.
            else {
                requests = requests.filter(req => req.status !== 'completed' && req.requestedBy === currentUser.name);
                document.getElementById('newMaintenanceBtn').style.display = 'block';
            }
            
            maintenanceList.innerHTML = requests.map(request => `
                <div class="room-card maintenance-request priority-${request.priority}" onclick="showMaintenanceDetail('${request.id}')">
                    <div class="room-header">
                        <div class="room-number">Room ${request.roomNumber}</div>
                        <div class="room-status status-${request.status}">
                            ${getRequestStatusText(request.status)}
                        </div>
                    </div>
                    <div class="room-info">
                        <div><strong>Type:</strong> ${getMaintenanceTypeText(request.type)}</div>
                        <div><strong>Priority:</strong> ${getPriorityText(request.priority)}</div>
                        <div><strong>Requested By:</strong> ${request.requestedBy}</div>
                        <div><strong>Date:</strong> ${request.createdAt.toLocaleDateString('en-US')}</div>
                        <div><strong>Description:</strong> ${request.description}</div>
                        ${request.assignedTo ? `<div><strong>Assigned To:</strong> ${users[request.assignedTo]?.name || 'Unknown'}</div>` : ''}
                    </div>
                    <div class="room-actions" onclick="event.stopPropagation();">
                        ${getMaintenanceActionButtons(request)}
                    </div>
                </div>
            `).join('');
        }

        function showMaintenanceDetail(requestId) {
            const request = maintenanceRequests[requestId];
            if (!request) return;

            // For maintenance staff, show the "Finish Job" button only for their own requests
            if (currentUser.department === 'maintenance' && (request.assignedTo === currentUser.username || request.status === 'pending')) {
                 if (request.status === 'in-progress') {
                     showCompleteModal(requestId);
                 } else if (request.status === 'assigned') {
                     alert('This job is assigned to you. Use the button to start the job.');
                 } else if (request.status === 'pending') {
                     alert('Use the button to accept this job.');
                 }
            } else {
                showRoomDetailModal(request.roomNumber);
            }
        }

        function getRequestStatusText(status) {
            const statuses = {
                'pending': 'Pending',
                'assigned': 'Assigned',
                'in-progress': 'In Progress',
                'completed': 'Completed'
            };
            return statuses[status] || status;
        }

        function getMaintenanceTypeText(type) {
            const types = {
                'electrical': 'Electrical',
                'plumbing': 'Plumbing',
                'hvac': 'HVAC',
                'furniture': 'Furniture',
                'bathroom': 'Bathroom',
                'other': 'Other'
            };
            return types[type] || type;
        }

        function getPriorityText(priority) {
            const priorities = {
                'low': 'Low',
                'medium': 'Medium',
                'high': 'High'
            };
            return priorities[priority] || priority;
        }

        function getMaintenanceActionButtons(request) {
            const dept = currentUser.department;
            let buttons = '';

            // Buttons for management
            if (dept === 'management') {
                switch(request.status) {
                    case 'pending':
                        buttons = `<button class="btn btn-primary" onclick="showAssignModal('${request.id}')">Assign Staff</button>
                                   <button class="btn btn-danger" onclick="deleteMaintenanceRequest('${request.id}')">Delete</button>`;
                        break;
                    default:
                        buttons = `<button class="btn btn-secondary" disabled>In Progress</button>`;
                }
            }
            // Buttons for maintenance staff
            else if (dept === 'maintenance') {
                 // If assigned to them or pending
                 if (request.assignedTo === currentUser.username || request.status === 'pending') {
                     switch(request.status) {
                         case 'pending':
                             buttons = `<button class="btn btn-primary" onclick="acceptMaintenanceJob('${request.id}')">Accept Job</button>`;
                             break;
                         case 'assigned':
                             buttons = `<button class="btn btn-warning" onclick="startMaintenanceJob('${request.id}')">Start Job</button>`;
                             break;
                         case 'in-progress':
                             buttons = `<button class="btn btn-success" onclick="showCompleteModal('${request.id}')">Finish Job</button>`;
                             break;
                     }
                 } else {
                     buttons = `<button class="btn btn-secondary" disabled>In Progress by others</button>`;
                 }
            }
            // Buttons for other departments
            else {
                 if (request.status === 'pending') {
                     buttons = `<button class="btn btn-danger" onclick="deleteMaintenanceRequest('${request.id}')">Delete Request</button>`;
                 } else {
                     buttons = `<button class="btn btn-secondary" disabled>Following Up</button>`;
                 }
            }

            return buttons;
        }
        
        function acceptMaintenanceJob(requestId) {
            const request = maintenanceRequests[requestId];
            if (request) {
                request.status = 'assigned';
                request.assignedTo = currentUser.username;
                changeRoomStatus(request.roomNumber, 'maintenance');
                addActivity(`${currentUser.name}: Accepted maintenance job - Room ${request.roomNumber}`);
                renderMaintenance();
                filterRooms();
            }
        }

        function startMaintenanceJob(requestId) {
            const request = maintenanceRequests[requestId];
            if (request) {
                request.status = 'in-progress';
                request.startTime = new Date();
                addActivity(`${currentUser.name}: Started maintenance job - Room ${request.roomNumber}`);
                renderMaintenance();
            }
        }
        
        // New Complete Modal Functions
        function showCompleteModal(requestId) {
            currentMaintenanceId = requestId;
            document.getElementById('completeModal').classList.add('active');
            document.getElementById('completionNote').value = '';
        }

        function closeCompleteModal() {
            document.getElementById('completeModal').classList.remove('active');
        }

        function completeJobWithNote() {
            const completionNote = document.getElementById('completionNote').value;
            const requestId = currentMaintenanceId;
            const request = maintenanceRequests[requestId];

            if (request) {
                request.status = 'completed';
                request.completedAt = new Date();
                request.completionNote = completionNote;

                // When completed, make the room ready for cleaning again
                changeRoomStatus(request.roomNumber, 'vacant-dirty');
                
                addActivity(`${currentUser.name}: Completed maintenance job - Room ${request.roomNumber}. Note: ${completionNote}`);
                closeCompleteModal();
                renderMaintenance();
                filterRooms(); // Refresh rooms screen to show new status
            }
        }
        
        function showAddStaffModal() {
            document.getElementById('staffModalTitle').textContent = 'Add New Staff';
            document.getElementById('saveStaffBtn').textContent = 'Add Staff';
            currentEditingStaff = null;
            document.getElementById('staffUsername').disabled = false;
            document.getElementById('staffPassword').disabled = false;
            document.getElementById('staffNumber').value = '';
            document.getElementById('staffName').value = '';
            document.getElementById('staffDepartment').value = 'housekeeping';
            document.getElementById('staffRole').value = 'staff';
            document.getElementById('staffUsername').value = '';
            document.getElementById('staffPassword').value = '';
            document.getElementById('staffPhone').value = '';
            document.getElementById('staffModal').classList.add('active');
        }

        function closeStaffModal() {
            document.getElementById('staffModal').classList.remove('active');
        }

        function showAddRoomModal() {
            document.getElementById('roomModal').classList.add('active');
        }

        function closeRoomModal() {
            document.getElementById('roomModal').classList.remove('active');
        }

        function showMaintenanceModal() {
            populateMaintenanceRooms();
            document.getElementById('maintenanceModal').classList.add('active');
        }

        function closeMaintenanceModal() {
            document.getElementById('maintenanceModal').classList.remove('active');
        }

        function populateMaintenanceRooms() {
            const select = document.getElementById('maintenanceRoom');
            select.innerHTML = '<option value="">Select a Room</option>' +
                Object.keys(rooms).map(roomNum => 
                    `<option value="${roomNum}">Room ${roomNum}</option>`
                ).join('');
        }

        function showAssignModal(requestId) {
            currentMaintenanceId = requestId;
            const staffSelect = document.getElementById('assignStaffSelect');
            
            const maintenanceStaff = Object.entries(users).filter(([username, user]) => 
                user.department === 'maintenance'
            );
            
            staffSelect.innerHTML = maintenanceStaff.map(([username, user]) =>
                `<option value="${username}">${user.name}</option>`
            ).join('');
            
            document.getElementById('assignModal').classList.add('active');
        }

        function closeAssignModal() {
            document.getElementById('assignModal').classList.remove('active');
        }

        function assignJob() {
            const assignedTo = document.getElementById('assignStaffSelect').value;
            if (currentMaintenanceId && assignedTo) {
                const request = maintenanceRequests[currentMaintenanceId];
                request.status = 'assigned';
                request.assignedTo = assignedTo;
                
                addActivity(`${currentUser.name}: Assigned maintenance job to ${users[assignedTo].name} - Room ${request.roomNumber}`);
                closeAssignModal();
                renderMaintenance();
                alert(`Job successfully assigned to ${users[assignedTo].name}!`);
            } else {
                alert('Please select a staff member.');
            }
        }
        
        function showRoomDetailModal(roomNumber) {
            const room = rooms[roomNumber];
            const detailContent = document.getElementById('roomDetailContent');
            
            let historyHtml = room.history.map(item => `
                <div class="timeline-item">
                    <div class="timeline-date">${item.timestamp.toLocaleString('en-US')}</div>
                    <div>
                        ${getHistoryEventText(item)} by <strong>${item.changedBy}</strong>
                    </div>
                </div>
            `).reverse().join('');

            detailContent.innerHTML = `
                <div class="room-card ${room.status} no-hover" style="box-shadow: none;">
                    <div class="room-header">
                        <div class="room-number">Room ${room.number}</div>
                        <div class="room-status status-${room.status}">
                            ${getStatusText(room.status)}
                        </div>
                    </div>
                    <div class="room-info" style="margin-bottom: 0;">
                        <div><strong>Floor:</strong> ${room.floor}</div>
                        <div><strong>Room Type:</strong> ${room.type.toUpperCase()}</div>
                        <div><strong>Number of Beds:</strong> ${room.beds} beds</div>
                        ${room.guestName ? `<div><strong>Guest:</strong> ${room.guestName}</div>` : ''}
                        <div><strong>Last Cleaned:</strong> ${room.lastCleaned.toLocaleDateString('en-US')}</div>
                    </div>
                </div>
                
                <div style="margin-top: 20px;">
                    <h4>Notes</h4>
                    <textarea id="roomNotesTextarea" rows="4" style="width: 100%; margin-top: 10px; border-radius: 8px; border: 1px solid #ddd; padding: 10px;">${room.notes || ''}</textarea>
                    <button class="btn btn-primary" style="margin-top: 10px;" onclick="saveRoomNotes('${roomNumber}')">Save Notes</button>
                </div>
                
                <hr style="margin: 20px 0;">
                
                <h4>Room History</h4>
                <div class="timeline">
                    ${historyHtml.length > 0 ? historyHtml : '<div>No history found.</div>'}
                </div>
            `;

            document.getElementById('detailModalTitle').textContent = `Room ${roomNumber} Details`;
            document.getElementById('roomDetailModal').classList.add('active');
        }

        function getHistoryEventText(item) {
            if (item.event === 'Check-in') {
                return `Checked in for **${item.guestName}**.`;
            } else if (item.event === 'Check-out') {
                return `Checked out.`;
            } else if (item.event === 'Note Added') {
                return `added a note. Note: "${item.note}"`;
            } else if (item.event === 'Maintenance Completed') {
                return `completed the maintenance job. Note: "${item.note}"`;
            } else if (item.status) {
                return `changed status from **${getStatusText(item.oldStatus)}** to **${getStatusText(item.status)}**.`;
            }
            return `performed an action.`;
        }

        function saveRoomNotes(roomNumber) {
            const notes = document.getElementById('roomNotesTextarea').value;
            if (roomNumber) {
                rooms[roomNumber].notes = notes;
                
                rooms[roomNumber].history.push({
                    timestamp: new Date(),
                    event: 'Note Added',
                    note: notes,
                    changedBy: currentUser.name
                });
                
                addActivity(`${currentUser.name}: Left a note for Room ${roomNumber}.`);
                showRoomDetailModal(roomNumber);
                alert('Notes successfully saved!');
            }
        }
        
        function closeRoomDetailModal() {
            document.getElementById('roomDetailModal').classList.remove('active');
            filterRooms();
        }

        function saveStaff() {
            const empNumber = document.getElementById('staffNumber').value.trim();
            const name = document.getElementById('staffName').value.trim();
            const department = document.getElementById('staffDepartment').value;
            const role = document.getElementById('staffRole').value;
            const username = document.getElementById('staffUsername').value.trim().toLowerCase();
            const password = document.getElementById('staffPassword').value.trim();
            const phone = document.getElementById('staffPhone').value.trim();

            if (!empNumber || !name || !username || !password || !phone) {
                alert('Please fill in all fields!');
                return;
            }

            if (!currentEditingStaff && users[username]) {
                alert('This username is already in use!');
                return;
            }

            const isEditing = !!currentEditingStaff;
            const targetUsername = isEditing ? currentEditingStaff : username;
            
            if (isEditing) {
                users[targetUsername].empNumber = empNumber;
                users[targetUsername].name = name;
                users[targetUsername].department = department;
                users[targetUsername].role = role;
                users[targetUsername].password = password;
                users[targetUsername].phone = phone;
                addActivity(`${currentUser.name}: Updated staff information: ${name} (${empNumber})`);
            } else {
                users[targetUsername] = {
                    password: password,
                    name: name,
                    department: department,
                    role: role,
                    empNumber: empNumber,
                    phone: phone
                };
                addActivity(`${currentUser.name}: Added new staff member: ${name} (${empNumber})`);
            }
            
            closeStaffModal();
            renderStaff();
            alert('Staff information saved.');
        }
        
        // New and robust staff search function
        function findUserByUsername(username) {
            const normalizedUsername = username.toLowerCase();
            for (const key in users) {
                if (users.hasOwnProperty(key) && key.toLowerCase() === normalizedUsername) {
                    return { key, user: users[key] };
                }
            }
            return null;
        }

        // Staff edit function
        function editStaff(username) {
            const foundUser = findUserByUsername(username);
            if (!foundUser) {
                alert('Staff not found!');
                return;
            }
            const { key, user } = foundUser;
            currentEditingStaff = key;
            
            document.getElementById('staffModalTitle').textContent = 'Edit Staff';
            document.getElementById('saveStaffBtn').textContent = 'Save';
            
            document.getElementById('staffNumber').value = user.empNumber;
            document.getElementById('staffName').value = user.name;
            document.getElementById('staffDepartment').value = user.department;
            document.getElementById('staffRole').value = user.role;
            document.getElementById('staffUsername').value = key; // Corrected: Use the key (username)
            document.getElementById('staffUsername').disabled = true;
            document.getElementById('staffPassword').value = user.password;
            document.getElementById('staffPhone').value = user.phone;
            
            document.getElementById('staffModal').classList.add('active');
        }

        // Staff delete function
        function deleteStaff(username) {
            const foundUser = findUserByUsername(username);
            if (!foundUser) {
                alert('Staff not found!');
                return;
            }
            const { key, user } = foundUser;
            
            if (confirm(`Do you want to delete staff member ${user.name} from the system?`)) {
                addActivity(`${currentUser.name}: Deleted staff member ${user.name}.`);
                delete users[key];
                renderStaff();
            }
        }

        function addRoom() {
            const roomNumber = document.getElementById('newRoomNumber').value.trim();
            const floor = parseInt(document.getElementById('newRoomFloor').value);
            const type = document.getElementById('newRoomType').value;
            const beds = parseInt(document.getElementById('newRoomBeds').value);

            if (!roomNumber) {
                alert('Please enter a room number!');
                return;
            }

            if (rooms[roomNumber]) {
                alert('This room number is already in use!');
                return;
            }

            rooms[roomNumber] = {
                number: roomNumber,
                floor: floor,
                type: type,
                beds: beds,
                status: 'vacant-clean',
                lastCleaned: new Date(),
                guestName: null,
                checkoutTime: null,
                notes: '',
                history: [{
                    timestamp: new Date(),
                    event: 'Room Created',
                    changedBy: currentUser.name
                }]
            };

            addActivity(`${currentUser.name}: Added new room: ${roomNumber}`);
            closeRoomModal();
            renderManagementRooms();
            
            document.getElementById('newRoomNumber').value = '';
        }

        function editRoom(roomNumber) {
            alert('Room editing functionality will be added.');
        }

        function deleteRoom(roomNumber) {
            if (confirm(`Do you want to delete room ${roomNumber} from the system?`)) {
                addActivity(`${currentUser.name}: Deleted room ${roomNumber}.`);
                delete rooms[roomNumber];
                renderManagementRooms();
            }
        }

        function createMaintenanceRequest() {
            const roomNumber = document.getElementById('maintenanceRoom').value;
            const type = document.getElementById('maintenanceType').value;
            const priority = document.getElementById('maintenancePriority').value;
            const description = document.getElementById('maintenanceDescription').value.trim();

            if (!roomNumber || !description) {
                alert('Please fill in the room and description fields!');
                return;
            }

            const id = 'maint_' + Date.now();
            maintenanceRequests[id] = {
                id: id,
                roomNumber: roomNumber,
                type: type,
                priority: priority,
                description: description,
                requestedBy: currentUser.name,
                department: currentUser.department,
                createdAt: new Date(),
                status: 'pending',
                assignedTo: null
            };

            addActivity(`${currentUser.name}: Created a maintenance request - Room ${roomNumber}`);
            
            closeMaintenanceModal();
            renderMaintenance();
            
            document.getElementById('maintenanceRoom').value = '';
            document.getElementById('maintenanceDescription').value = '';
        }

        function deleteMaintenanceRequest(requestId) {
            if (confirm('Do you want to delete this maintenance request?')) {
                const request = maintenanceRequests[requestId];
                addActivity(`${currentUser.name}: Deleted maintenance request - Room ${request.roomNumber}`);
                delete maintenanceRequests[requestId];
                renderMaintenance();
            }
        }

        function renderChat() {
            const chatBox = document.getElementById('chatBox');
            chatBox.innerHTML = chatMessages.map(msg => `
                <div class="chat-message">
                    <strong>${msg.senderName}</strong> <span class="timestamp">${msg.timestamp.toLocaleTimeString('en-US')}</span>
                    <p>${msg.message}</p>
                </div>
            `).join('');
            chatBox.scrollTop = chatBox.scrollHeight;
        }

        function sendMessage() {
            const chatInput = document.getElementById('chatMessage');
            const messageText = chatInput.value.trim();
            if (messageText) {
                chatMessages.push({
                    senderName: currentUser.name,
                    message: messageText,
                    timestamp: new Date()
                });
                chatInput.value = '';
                renderChat();
            }
        }

        function renderReports() {
            const reportContent = document.getElementById('reportContent');
            const dept = currentUser.department;
            
            if (dept === 'management') {
                reportContent.innerHTML = getManagerReports();
            } else if (dept === 'housekeeping') {
                reportContent.innerHTML = getHousekeepingReports();
            } else if (dept === 'maintenance') {
                reportContent.innerHTML = getMaintenanceReports();
            } else if (dept === 'front-office') {
                reportContent.innerHTML = getFrontOfficeReports();
            }
        }

        function getManagerReports() {
            const totalStaff = Object.keys(users).length -1; // -1 to exclude manager
            const totalRooms = Object.keys(rooms).length;
            const pendingRequests = Object.values(maintenanceRequests).filter(req => req.status === 'pending').length;
            const completedRequests = Object.values(maintenanceRequests).filter(req => req.status === 'completed').length;

            return `
                <div class="stats">
                    <div class="stat-card">
                        <div class="stat-number">${totalStaff}</div>
                        <div class="stat-label">Total Staff</div>
                    </div>
                    <div class="stat-card">
                        <div class="stat-number">${totalRooms}</div>
                        <div class="stat-label">Total Rooms</div>
                    </div>
                    <div class="stat-card">
                        <div class="stat-number">${pendingRequests}</div>
                        <div class="stat-label">Pending Maintenance</div>
                    </div>
                    <div class="stat-card">
                        <div class="stat-number">${completedRequests}</div>
                        <div class="stat-label">Completed Maintenance</div>
                    </div>
                </div>
                <h4>Recent Activities</h4>
                <div style="margin-top: 20px;">
                    ${activityLog.slice(-10).reverse().map(log => `
                        <div style="background: #f8f9fa; padding: 15px; border-radius: 10px; margin-bottom: 10px;">
                            <div style="font-weight: 600; color: #333;">${log.message}</div>
                            <div style="font-size: 12px; color: #666; margin-top: 5px;">
                                ${log.timestamp.toLocaleString('en-US')}
                            </div>
                        </div>
                    `).join('')}
                </div>
            `;
        }

        function getHousekeepingReports() {
            const cleanedToday = activityLog.filter(log => 
                log.timestamp.toDateString() === new Date().toDateString() && 
                log.message.includes('status changed') && 
                log.message.includes(currentUser.name) &&
                log.message.includes('Clean')
            ).length;
            
            const myDirtyRooms = Object.values(rooms).filter(room => room.status === 'vacant-dirty' || room.status === 'occupied-dirty').length;

            return `
                <div class="stats">
                    <div class="stat-card">
                        <div class="stat-number">${cleanedToday}</div>
                        <div class="stat-label">Rooms Cleaned Today</div>
                    </div>
                    <div class="stat-card">
                        <div class="stat-number">${myDirtyRooms}</div>
                        <div class="stat-label">Pending Cleaning</div>
                    </div>
                </div>
                <h4>Maintenance Requests</h4>
                <div style="margin-top: 20px;">
                    ${Object.values(maintenanceRequests).filter(req => req.status !== 'completed').map(req => `
                        <div style="background: #f8f9fa; padding: 15px; border-radius: 10px; margin-bottom: 10px;">
                            <div style="font-weight: 600; color: #333;">Room ${req.roomNumber} - ${getMaintenanceTypeText(req.type)}</div>
                            <div style="font-size: 12px; color: #666; margin-top: 5px;">
                                Status: ${getRequestStatusText(req.status)} | Priority: ${getPriorityText(req.priority)}
                            </div>
                        </div>
                    `).join('')}
                </div>
            `;
        }
        
        function getMaintenanceReports() {
            const myCompletedToday = Object.values(maintenanceRequests).filter(req =>
                req.completedAt && req.completedAt.toDateString() === new Date().toDateString() &&
                req.assignedTo === currentUser.username
            ).length;
            
            return `
                <div class="stats">
                    <div class="stat-card">
                        <div class="stat-number">${myCompletedToday}</div>
                        <div class="stat-label">Completed Today</div>
                    </div>
                    <div class="stat-card">
                        <div class="stat-number">${Object.values(maintenanceRequests).filter(req => req.assignedTo === currentUser.username && req.status !== 'completed').length}</div>
                        <div class="stat-label">My Assigned Jobs</div>
                    </div>
                </div>
                <h4>Open Maintenance Requests</h4>
                <div style="margin-top: 20px;">
                    ${Object.values(maintenanceRequests).filter(req => 
                        req.status !== 'completed'
                    ).reverse().map(req => `
                        <div style="background: #f8f9fa; padding: 15px; border-radius: 10px; margin-bottom: 10px;">
                            <div style="font-weight: 600; color: #333;">Room ${req.roomNumber} - ${getMaintenanceTypeText(req.type)}</div>
                            <div style="font-size: 12px; color: #666; margin-top: 5px;">
                                Priority: ${getPriorityText(req.priority)} | Status: ${getRequestStatusText(req.status)}
                            </div>
                            <div style="font-size: 14px; margin-top: 10px;">
                                ${req.description}
                            </div>
                        </div>
                    `).join('')}
                </div>
            `;
        }
        
        function getFrontOfficeReports() {
            const checkinsToday = activityLog.filter(log => 
                log.timestamp.toDateString() === new Date().toDateString() &&
                log.message.includes('check-in')
            ).length;
            
            const checkoutsToday = activityLog.filter(log => 
                log.timestamp.toDateString() === new Date().toDateString() &&
                log.message.includes('check-out')
            ).length;

            return `
                <div class="stats">
                    <div class="stat-card">
                        <div class="stat-number">${checkinsToday}</div>
                        <div class="stat-label">Today's Check-ins</div>
                    </div>
                    <div class="stat-card">
                        <div class="stat-number">${checkoutsToday}</div>
                        <div class="stat-label">Today's Check-outs</div>
                    </div>
                </div>
                <h4>Room Occupancy</h4>
                <div style="margin-top: 20px;">
                    <p>Available Rooms: ${Object.values(rooms).filter(room => room.status === 'vacant-clean').length}</p>
                    <p>Occupied Rooms: ${Object.values(rooms).filter(room => room.status.includes('occupied')).length}</p>
                    <p>In Maintenance/Out of Order: ${Object.values(rooms).filter(room => room.status === 'maintenance' || room.status === 'out-of-order').length}</p>
                </div>
            `;
        }
        
        function addActivity(message) {
            activityLog.push({ message, timestamp: new Date() });
            console.log(message);
        }

        function logout() {
            currentUser = null;
            document.getElementById('loginScreen').classList.add('active');
            document.getElementById('mainScreen').classList.remove('active');
            document.getElementById('username').value = '';
            document.getElementById('password').value = '';
        }

        window.onload = initializeSystem;
    </script>
</body>
</html>
