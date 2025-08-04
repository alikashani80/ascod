<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Random Word Generator</title>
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
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 20px;
        }

        .container {
            background: white;
            border-radius: 20px;
            padding: 40px;
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
            max-width: 600px;
            width: 100%;
            text-align: center;
        }

        h1 {
            color: #333;
            font-size: 2.5rem;
            margin-bottom: 10px;
            font-weight: 700;
        }

        .subtitle {
            color: #666;
            font-size: 1.1rem;
            margin-bottom: 40px;
        }

        .words-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(120px, 1fr));
            gap: 15px;
            margin-bottom: 40px;
        }

        .word-card {
            background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
            color: white;
            padding: 20px 15px;
            border-radius: 15px;
            font-size: 1.1rem;
            font-weight: 600;
            text-transform: capitalize;
            box-shadow: 0 8px 16px rgba(240, 147, 251, 0.3);
            transition: transform 0.3s ease, box-shadow 0.3s ease;
            cursor: default;
        }

        .word-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 12px 24px rgba(240, 147, 251, 0.4);
        }

        .refresh-btn {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            border: none;
            padding: 15px 30px;
            border-radius: 50px;
            font-size: 1.1rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 8px 16px rgba(102, 126, 234, 0.3);
        }

        .refresh-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 12px 24px rgba(102, 126, 234, 0.4);
        }

        .refresh-btn:active {
            transform: translateY(0);
        }

        @media (max-width: 480px) {
            .container {
                padding: 30px 20px;
            }
            
            h1 {
                font-size: 2rem;
            }
            
            .words-grid {
                grid-template-columns: repeat(2, 1fr);
                gap: 12px;
            }
            
            .word-card {
                padding: 15px 10px;
                font-size: 1rem;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>🎲 Word Generator</h1>
        <p class="subtitle">Discover 10 random English words</p>
        
        <div class="words-grid" id="wordsGrid">
            <!-- Words will be populated here -->
        </div>
        
        <button class="refresh-btn" onclick="generateWords()">
            🔄 Generate New Words
        </button>
    </div>

    <script>
        // Collection of common English words
        const wordBank = [
            'adventure', 'beautiful', 'creative', 'delicious', 'elephant', 'fantastic', 'gorgeous', 'harmony',
            'incredible', 'joyful', 'kindness', 'laughter', 'magnificent', 'nature', 'optimistic', 'peaceful',
            'quality', 'radiant', 'sunshine', 'treasure', 'umbrella', 'victory', 'wonderful', 'xylophone',
            'yesterday', 'zephyr', 'amazing', 'brilliant', 'charming', 'dazzling', 'elegant', 'fabulous',
            'graceful', 'happiness', 'inspiring', 'jubilant', 'knowledge', 'luminous', 'marvelous', 'nostalgic',
            'outstanding', 'pleasant', 'quaint', 'remarkable', 'spectacular', 'tranquil', 'unique', 'vibrant',
            'whimsical', 'xenial', 'youthful', 'zealous', 'butterfly', 'mountain', 'ocean', 'rainbow',
            'starlight', 'melody', 'crystal', 'garden', 'horizon', 'journey', 'mystery', 'paradise',
            'serenity', 'twilight', 'universe', 'whisper', 'blossom', 'cascade', 'dream', 'enchant',
            'freedom', 'gentle', 'hope', 'imagine', 'magic', 'noble', 'passion', 'quest',
            'radiance', 'spirit', 'triumph', 'vision', 'wisdom', 'courage', 'destiny', 'energy',
            'fortune', 'glory', 'honor', 'infinity', 'legend', 'miracle', 'power', 'strength',
            'thunder', 'velocity', 'wonder', 'champion', 'diamond', 'emerald', 'flame', 'golden',
            'lightning', 'phoenix', 'silver', 'storm', 'tiger', 'volcano', 'warrior', 'dragon',
            'falcon', 'glacier', 'hurricane', 'island', 'jungle', 'kingdom', 'labyrinth', 'meteor'
        ];

        function getRandomWords(count) {
            const shuffled = [...wordBank].sort(() => 0.5 - Math.random());
            return shuffled.slice(0, count);
        }

        function generateWords() {
            const wordsGrid = document.getElementById('wordsGrid');
            const randomWords = getRandomWords(10);
            
            // Clear existing words
            wordsGrid.innerHTML = '';
            
            // Add new words with a slight delay for animation effect
            randomWords.forEach((word, index) => {
                setTimeout(() => {
                    const wordCard = document.createElement('div');
                    wordCard.className = 'word-card';
                    wordCard.textContent = word;
                    wordCard.style.opacity = '0';
                    wordCard.style.transform = 'translateY(20px)';
                    
                    wordsGrid.appendChild(wordCard);
                    
                    // Animate in
                    setTimeout(() => {
                        wordCard.style.transition = 'all 0.5s ease';
                        wordCard.style.opacity = '1';
                        wordCard.style.transform = 'translateY(0)';
                    }, 50);
                }, index * 100);
            });
        }

        // Generate initial words when page loads
        document.addEventListener('DOMContentLoaded', generateWords);
    </script>
<script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'969c29eed646dc88',t:'MTc1NDI5MDY4MC4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
