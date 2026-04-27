# new-hw-23
<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <title>hw23 - 資訊管理作業</title>
    <style>
        body { font-family: 'Roboto', sans-serif; background-color: #f6f6f6; display: flex; justify-content: center; padding-top: 50px; }
        .content-wrapper { width: 496px; }
        .image-container { position: relative; background: #ffffff; padding: 20px; border: 1px solid #cecece; }
        .main-image { width: 100%; display: block; }
        
        .spec-button { 
            height: 22px; border-radius: 8px; padding: 0 10px;
            background-color: #ffffff; border: 1px solid #2f2f2f; color: #2f2f2f;
            font-size: 13px; cursor: pointer;
            position: absolute; top: 35px; right: 35px;
            transition: background-color 0.2s; 
        }
        .spec-button:hover { background-color: #f0f0f0; }

        .info-panel { background-color: #e8f3ff; border-top: 1px solid #cfddff; padding: 10px 20px; font-size: 13px; color: #707070; line-height: 1.6; margin-top: 10px; }
        .hidden { display: none; }
    </style>
</head>
<body>

<div class="content-wrapper">
    <div class="image-container">
        <img src="https://via.placeholder.com/450x240" alt="Sample View" class="main-image">
        <button id="infoBtn" class="spec-button">查看資訊</button>
    </div>

    <div id="infoPanel" class="info-panel hidden">
        <p><strong>修改日期:</strong> 2017/10/12</p>
        <p><strong>類型:</strong> JPG</p>
        <p><strong>大小:</strong> 466.97KB</p>
        <p><strong>路徑:</strong> /vdesigncenter.qnap.com/tw/DesignCenter/...</p>
    </div>
</div>

<script>
    const btn = document.getElementById('infoBtn');
    const panel = document.getElementById('infoPanel');

    btn.addEventListener('click', () => {
        panel.classList.toggle('hidden');
    });
</script>

</body>
</html>
