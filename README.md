<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Nexus Social | CEO Edition</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <style>
        body { background: #0f172a; color: white; -webkit-tap-highlight-color: transparent; }
        .nexus-gradient { background: linear-gradient(135deg, #f97316 0%, #ea580c 100%); }
        .glass { background: rgba(30, 41, 59, 0.7); backdrop-filter: blur(12px); border: 1px solid rgba(255,255,255,0.1); }
        @keyframes fadeIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }
        .post-anim { animation: fadeIn 0.4s ease-out; }
    </style>
</head>
<body class="font-sans">

    <nav class="fixed top-0 w-full glass z-50 p-4 flex justify-between items-center">
        <h1 class="text-2xl font-black tracking-tighter text-orange-500">NEXUS</h1>
        <div class="flex space-x-5 text-xl">
            <i class="fas fa-search hover:text-orange-400 cursor-pointer transition"></i>
            <i class="fas fa-comment-dots hover:text-orange-400 cursor-pointer transition"></i>
        </div>
    </nav>

    <main class="mt-20 mb-24 max-w-md mx-auto px-4">
        <div class="flex space-x-4 overflow-x-auto pb-4 mb-4 no-scrollbar">
            <div class="flex-shrink-0 text-center">
                <div class="w-16 h-16 rounded-full border-2 border-orange-500 p-0.5"><img src="https://i.pravatar.cc/150?u=me" class="rounded-full w-full h-full object-cover"></div>
                <span class="text-[10px] mt-1 block text-gray-400">Seninle</span>
            </div>
            </div>

        <div class="glass p-4 rounded-3xl mb-8">
            <textarea id="postText" class="w-full bg-transparent border-none focus:outline-none text-sm" placeholder="Dünyaya ne anlatmak istersin?" rows="2"></textarea>
            <div id="previewBox" class="hidden relative mt-2 mb-2">
                <img id="imgPreview" class="w-full h-48 object-cover rounded-2xl">
                <button onclick="clearImage()" class="absolute top-2 right-2 bg-black/50 p-2 rounded-full text-xs">✕</button>
            </div>
            <div class="flex justify-between items-center mt-3 pt-3 border-t border-gray-700/50">
                <label class="text-orange-500 cursor-pointer hover:scale-110 transition active:scale-95">
                    <i class="fas fa-camera text-xl"></i>
                    <input type="file" id="fileInput" class="hidden" accept="image/*" onchange="handleFile(event)">
                </label>
                <button onclick="publishPost()" class="nexus-gradient px-8 py-2 rounded-full font-bold text-sm shadow-lg shadow-orange-600/30 active:scale-95 transition">Paylaş</button>
            </div>
        </div>

        <div id="feed" class="space-y-6">
            <div class="glass rounded-3xl overflow-hidden post-anim">
                <div class="p-4 flex items-center space-x-3">
                    <div class="w-10 h-10 rounded-full nexus-gradient flex items-center justify-center font-bold">N</div>
                    <div><h4 class="text-sm font-bold">Nexus Bot</h4><p class="text-[10px] text-gray-500">Az önce</p></div>
                </div>
                <div class="px-4 pb-3 text-sm text-gray-200">Nexus'un dünyasına hoş geldin! İlk paylaşımını yapmaya ne dersin? 🚀</div>
                <div class="p-4 flex space-x-6 border-t border-gray-700/30 text-gray-400">
                    <button onclick="this.classList.toggle('text-red-500')" class="transition"><i class="fas fa-heart"></i></button>
                    <button><i class="fas fa-comment"></i></button>
                    <button><i class="fas fa-share"></i></button>
                </div>
            </div>
        </div>
    </main>

    <footer class="fixed bottom-0 w-full glass p-5 flex justify-around items-center rounded-t-[35px]">
        <i class="fas fa-home text-orange-500 text-2xl"></i>
        <i class="fas fa-compass text-gray-500 text-2xl"></i>
        <i class="fas fa-plus-circle text-gray-500 text-2xl"></i>
        <i class="fas fa-bell text-gray-500 text-2xl"></i>
        <i class="fas fa-user text-gray-500 text-2xl"></i>
    </footer>

    <script>
        function handleFile(e) {
            const file = e.target.files[0];
            if (file) {
                const reader = new FileReader();
                reader.onload = () => {
                    document.getElementById('imgPreview').src = reader.result;
                    document.getElementById('previewBox').classList.remove('hidden');
                }
                reader.readAsDataURL(file);
            }
        }

        function clearImage() {
            document.getElementById('previewBox').classList.add('hidden');
            document.getElementById('fileInput').value = '';
        }

        function publishPost() {
            const text = document.getElementById('postText').value;
            const img = document.getElementById('imgPreview').src;
            const hasImg = !document.getElementById('previewBox').classList.contains('hidden');

            if (!text && !hasImg) return;

            const post = `
                <div class="glass rounded-3xl overflow-hidden post-anim">
                    <div class="p-4 flex items-center space-x-3">
                        <div class="w-10 h-10 rounded-full border-2 border-orange-500 p-0.5"><img src="https://i.pravatar.cc/150?u=me" class="rounded-full w-full h-full object-cover"></div>
                        <div><h4 class="text-sm font-bold">Sen</h4><p class="text-[10px] text-gray-500">Şimdi</p></div>
                    </div>
                    ${hasImg ? `<img src="${img}" class="w-full max-h-80 object-cover">` : ''}
                    <div class="p-4 text-sm text-gray-200">${text}</div>
                    <div class="p-4 flex space-x-6 border-t border-gray-700/30 text-gray-400">
                        <button onclick="this.classList.toggle('text-red-500')" class="transition"><i class="fas fa-heart"></i></button>
                        <button><i class="fas fa-comment"></i></button>
                    </div>
                </div>`;
            
            document.getElementById('feed').insertAdjacentHTML('afterbegin', post);
            document.getElementById('postText').value = '';
            clearImage();
        }
    </script>
</body>
</html>

