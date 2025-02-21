<!DOCTYPE html> 
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Đội hình xuất sắc nhất mọi thời đại</title>
    <style>
        body {
            background: url('https://firstsportz.com/wp-content/uploads/2023/01/IMG_COM_20230117_2302_49_2151-1024x768.jpg') center/cover;
            color: white;
            font: bold 24px Arial, sans-serif;
            text-align: center;
            padding: 20px;
        }
        .container {
            width: 80%;
            margin: auto;
            padding: 10px;
        }
        .nav button {
            margin: 5px;
            padding: 10px;
            cursor: pointer;a
        }
        .content { display: flex; justify-content: space-around; }
        .hidden { display: none; }
        .field {
            width: 500px; height: 700px;
            background: green;
            border: 5px solid white;
            margin: auto;
            position: relative;
        }
        .player {
            font-size: 20px;
            position: absolute;
            background: rgba(255, 255, 255, 0.8);
            padding: 5px;
            border-radius: 5px;
            font-weight: bold;
        }
        .selected {
            background-color: green !important; 
            color: white !important;
            border: 2px solid white;
        }
    .gioithieu{ text-align: justify;}
    </style>
    <script>
        function showSection(section) {
            document.querySelectorAll('.content > div').forEach(div => div.classList.add('hidden'));
            document.getElementById(section).classList.remove('hidden');
        }

        function vote(position, name, event) {
    document.getElementById(position).innerText = `${position.toUpperCase()}: ${name}`;
    
    document.querySelectorAll(`button[data-position="${position}"]`).forEach(btn => {
        btn.classList.remove('selected');
    });

    event.target.classList.add('selected');
}

        
    </script>
</head>
<body>
    <div class="container">
        <h1>TOTW - Bình Chọn Cầu Thủ Xuất Sắc</h1>
        <div class="nav">
            <button onclick="showSection('ranking')">Bảng Xếp Hạng</button>
            <button onclick="showSection('voting')">Bình Chọn Cầu Thủ</button>
            <button onclick="showSection('introduce')">Giới thiệu</button>
        </div>
        <div class="content">
            <div id="introduce" class ="hidden">
                <div class="gioithieu">
                <p><h1>.....Giới thiệu về bình chọn TOTY 2025......</h1><br>

<h2>1. TOTY 2025 là gì?</h2><br><br>

TOTY (Team of the Year) là giải thưởng vinh danh những cầu thủ bóng đá xuất sắc nhất trong năm. Sự kiện này do EA SPORTS tổ chức, và người hâm mộ trên toàn thế giới có thể tham gia bình chọn để chọn ra đội hình tiêu biểu. TOTY 2025 đánh dấu sự kiện thường niên quan trọng trong cộng đồng bóng đá 
<br>
<h2>2. Cách thức bình chọn TOTY 2025</h2><br><br>

Học sinh có thể tham gia bình chọn bằng cách truy cập trang web chính thức của chúng tôi. Mỗi người sẽ chọn 11 cầu thủ xuất sắc nhất cho từng vị trí trong đội hình:
<br><br>
-Thủ môn (GK): Chọn người có phong độ ổn định nhất.
<br>
<br>
-Hậu vệ (DF): 4 cầu thủ có khả năng phòng ngự xuất sắc.
<br><br>
-Tiền vệ (MF): 3 cầu thủ sáng tạo và kiểm soát trận đấu tốt.
<br><br>
-Tiền đạo (FW): 3 cầu thủ ghi bàn nhiều nhất và có kỹ thuật ấn tượng.
<br><br>

Sau khi bình chọn, EA SPORTS sẽ tổng hợp kết quả và công bố đội hình chính thức vào tháng 1 năm 2025.
<br><br>
<h2>3. Lợi ích của việc tham gia bình chọn TOTY 2025</h2>
<br><br>
-Thể hiện sự yêu thích bóng đá: Học sinh có thể đóng góp ý kiến về cầu thủ mà mình yêu thích.
<br><br>
-Nâng cao kiến thức bóng đá: Khi tham gia bình chọn, học sinh có cơ hội tìm hiểu về phong độ của các cầu thủ.
<br><br>
-Gắn kết cộng đồng: Thảo luận với bạn bè về cầu thủ nào xứng đáng góp mặt trong đội hình TOTY.

<br><br>
<h2>4. Kết luận</h2>
<br><br>
Bình chọn TOTY 2025 là cơ hội để học sinh thể hiện sự đam mê bóng đá và tham gia vào một sự kiện mang tầm quốc tế. Hãy cùng tham gia để chọn ra những cầu thủ xuất sắc nhất trong năm!</p>
                </div>   
            </div>
            
            <div id="ranking" class="hidden">
                <h2>Bảng Xếp Hạng</h2>
                <div class="field">
                    <div class="player" style="top: 5%; left: 40%;" id="st">ST: ???</div>
                    <div class="player" style="top: 20%; left: 10%;" id="lw">LW: ???</div>
                    <div class="player" style="top: 20%; left: 70%;" id="rw">RW: ???</div>
                    <div class="player" style="top: 40%; left: 20%;" id="cm1">CM1: ???</div>
                    <div class="player" style="top: 40%; left: 60%;" id="cm2">CM2: ???</div>
                    <div class="player" style="top: 50%; left: 40%;" id="cdm">CDM: ???</div>
                    <div class="player" style="top: 65%; left: 10%;" id="lb">LB: ???</div>
                    <div class="player" style="top: 65%; left: 75%;" id="rb">RB: ???</div>
                    <div class="player" style="top: 75%; left: 23%;" id="cb1">CB1: ???</div>
                    <div class="player" style="top: 75%; left: 55%;" id="cb2">CB2: ???</div>
                    <div class="player" style="top: 90%; left: 40%;" id="gk">GK: ???</div>
                </div>
            </div>
            <div id="voting" class="hidden">
                <h2>Bình Chọn Cầu Thủ</h2>
                <p>Attacker:<br>
                    <button data-position="st" onclick="vote('st', 'V. Gyokeres', event)">V. Gyokeres</button>
                    <button data-position="st" onclick="vote('st', 'K. Mbappe', event)">K. Mbappe</button>
                    <button data-position="st" onclick="vote('st', 'Kane', event)">Kane</button>
                    <button data-position="st" onclick="vote('st', 'E. Haaland', event)">E. Haaland</button>
                    <button data-position="st" onclick="vote('st', 'Ronaldo', event)">Ronaldo</button>
                </p>
                <p>Left Winger:<br>
                    <button data-position="lw" onclick="vote('lw', 'Nico Williams', event)">Nico Williams</button>
                    <button data-position="lw" onclick="vote('lw', 'P. Foden', event)">P. Foden</button>
                    <button data-position="lw" onclick="vote('lw', 'J. Vinicius', event)">J. Vinicius</button>
                </p>
                <p>Right Winger:<br>
                    <button data-position="rw" onclick="vote('rw', 'Lamine Jamal', event)">Lamine Jamal</button>
                    <button data-position="rw" onclick="vote('rw', 'M. Salah', event)">M. Salah</button>
                    <button data-position="rw" onclick="vote('rw', 'Messi', event)">Messi</button>
                    <button data-position="rw" onclick="vote('rw', 'Dembele', event)">Dembele</button>
                </p>       
                <p>Central Midfielder:<br>
                    <button data-position="cm1" onclick="vote('cm1', 'Palmer', event)">Palmer</button>
                    <button data-position="cm1" onclick="vote('cm1', 'D. Rice', event)">D. Rice</button>
                    <button data-position="cm2" onclick="vote('cm2', 'F. Valverde', event)">F. Valverde</button>
                    <button data-position="cm2" onclick="vote('cm2', 'De Bruyne', event)">De Bruyne</button>
                <p>Central Defensive Midfielder:<br>
                    <button data-position="cdm" onclick="vote('cdm', 'Rodri', event)">Rodri</button>
                    <button data-position="cdm" onclick="vote('cdm', 'J. Bellingham', event)">J. Bellingham</button>
                </p>
                <p>Left Back:<br>
                    <button data-position="lb" onclick="vote('lb', 'T. Hernandez', event)">T. Hernandez</button>
                    <button data-position="lb" onclick="vote('lb', 'Grimaldo', event)">Grimaldo</button>
                    <button data-position="lb" onclick="vote('lb', 'F. Dimarco', event)">F. Dimarco</button>
                </p>
                <p>Right Back:<br>
                    <button data-position="rb" onclick="vote('rb', 'J. Frimpong', event)">J. Frimpong</button>
                    <button data-position="rb" onclick="vote('rb', 'Carvajal', event)">Carvajal</button>
                    <button data-position="rb" onclick="vote('rb', 'J. Kimmich', event)">J. Kimmich</button>
                </p>
                <p>Center Back:<br>
                    <button data-position="cb1" onclick="vote('cb1', 'Saliba', event)">Saliba</button>
                    <button data-position="cb1" onclick="vote('cb1', 'A. Rudiger', event)">A. Rudiger</button>
                    <button data-position="cb2" onclick="vote('cb2', 'Van Dijk', event)">Van Dijk</button>
                    <button data-position="cb2" onclick="vote('cb2', 'Ruben Dias', event)">Ruben Dias</button>
                </p>
                <p>Goalkeeper:<br>
                    <button data-position="gk" onclick="vote('gk', 'G. Kobel', event)">G. Kobel</button>
                    <button data-position="gk" onclick="vote('gk', 'E. Martinez', event)">E. Martinez</button>
                    <button data-position="gk" onclick="vote('gk', 'Donnarumma', event)">Donnarumma</button>
                </p>
        </div>
    </div>
</body>
</html>

