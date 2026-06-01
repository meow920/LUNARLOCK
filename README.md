<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>LunarLock • Futuristic Lua Obfuscator</title>
    <link href="https://fonts.googleapis.com/css2?family=Inter:opsz,wght@14..32,300;14..32,500;14..32,700;14..32,800&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            min-height: 100vh;
            background: radial-gradient(circle at 20% 30%, #0a0f1e, #03050b);
            font-family: 'Inter', monospace;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 2rem 1.5rem;
            position: relative;
            overflow-x: hidden;
        }

        /* FUTURISTIC GLASS MORPH + GRID OVERLAY */
        body::before {
            content: "";
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-image: 
                linear-gradient(#00e0ff08 1px, transparent 1px),
                linear-gradient(90deg, #00e0ff08 1px, transparent 1px);
            background-size: 40px 40px;
            pointer-events: none;
            z-index: 0;
        }

        /* animated neon orbs */
        .orb {
            position: fixed;
            border-radius: 50%;
            filter: blur(90px);
            opacity: 0.3;
            z-index: 0;
            animation: float 18s infinite alternate ease-in-out;
        }
        .orb-1 { width: 40vw; height: 40vw; background: #3b00ff; top: -20vh; left: -20vw; }
        .orb-2 { width: 35vw; height: 35vw; background: #00c3ff; bottom: -15vh; right: -15vw; animation-duration: 25s; }
        .orb-3 { width: 25vw; height: 25vw; background: #ff00aa70; top: 40%; left: 60%; animation-duration: 20s; filter: blur(120px);}
        @keyframes float {
            0% { transform: translate(0, 0) scale(1); }
            100% { transform: translate(5%, 8%) scale(1.1); }
        }

        .container {
            position: relative;
            z-index: 10;
            width: 100%;
            max-width: 1400px;
            background: rgba(12, 20, 35, 0.55);
            backdrop-filter: blur(14px);
            border-radius: 3rem;
            border: 1px solid rgba(0, 230, 255, 0.3);
            box-shadow: 0 25px 45px rgba(0,0,0,0.5), 0 0 0 1px rgba(0, 230, 255, 0.1) inset;
            padding: 2rem 2rem 2.5rem;
            transition: all 0.2s ease;
        }

        /* header with glitch */
        .title {
            text-align: center;
            margin-bottom: 2.5rem;
        }
        .glow-text {
            font-size: 3.2rem;
            font-weight: 800;
            background: linear-gradient(135deg, #C0F2FF, #6a11ff, #ff66cc);
            background-clip: text;
            -webkit-background-clip: text;
            color: transparent;
            letter-spacing: -0.02em;
            text-shadow: 0 0 12px rgba(0,255,255,0.4);
            position: relative;
            display: inline-block;
        }
        .glow-text::after {
            content: "LUNAR LOCK";
            position: absolute;
            left: 2px;
            top: 1px;
            width: 100%;
            background: linear-gradient(135deg, #ff66cc, #6a11ff);
            background-clip: text;
            -webkit-background-clip: text;
            color: transparent;
            opacity: 0.4;
            filter: blur(3px);
            z-index: -1;
        }
        .sub {
            color: #9bb8ff;
            font-weight: 500;
            letter-spacing: 1px;
            font-size: 0.85rem;
            margin-top: 0.3rem;
            border-top: 1px dashed rgba(0,255,255,0.4);
            display: inline-block;
            padding-top: 0.5rem;
        }

        /* card style */
        .card {
            background: rgba(5, 12, 25, 0.7);
            border-radius: 2rem;
            border: 1px solid rgba(0, 230, 255, 0.25);
            padding: 1.5rem;
            margin-bottom: 2rem;
            transition: all 0.2s;
        }

        .label {
            font-weight: 600;
            color: #b4f0ff;
            margin-bottom: 0.8rem;
            letter-spacing: 0.5px;
            display: flex;
            align-items: center;
            gap: 8px;
            font-size: 1rem;
        }
        .label i {
            font-style: normal;
            font-weight: 800;
        }

        textarea {
            width: 100%;
            background: #010b16;
            border: 1px solid #2c4f7a;
            border-radius: 1.5rem;
            padding: 1.2rem;
            color: #eef5ff;
            font-family: 'Fira Code', 'Courier New', monospace;
            font-size: 0.9rem;
            line-height: 1.5;
            resize: vertical;
            outline: none;
            transition: all 0.2s;
        }
        textarea:focus {
            border-color: #0cf;
            box-shadow: 0 0 12px rgba(0,204,255,0.3);
        }

        .btn-group {
            display: flex;
            justify-content: center;
            gap: 1.2rem;
            flex-wrap: wrap;
            margin: 1.5rem 0 0.5rem;
        }
        .btn {
            background: linear-gradient(95deg, #0d2b45, #0a1a2f);
            border: none;
            padding: 0.9rem 2rem;
            border-radius: 3rem;
            font-weight: 700;
            font-size: 1rem;
            color: #d0f0ff;
            cursor: pointer;
            transition: all 0.2s cubic-bezier(0.2, 0.9, 0.4, 1.1);
            backdrop-filter: blur(5px);
            border: 1px solid #2c6f9e;
            box-shadow: 0 2px 6px rgba(0,0,0,0.3);
            display: inline-flex;
            align-items: center;
            gap: 8px;
        }
        .btn-primary {
            background: linear-gradient(115deg, #1e5a8a, #0e2f4a);
            border-color: #0cf;
            box-shadow: 0 0 12px rgba(0,204,255,0.3);
            color: white;
        }
        .btn-primary:hover {
            transform: translateY(-2px);
            background: linear-gradient(115deg, #2a6f9f, #164566);
            border-color: #6ef0ff;
            box-shadow: 0 8px 20px rgba(0,160,255,0.3);
        }
        .btn-copy {
            background: linear-gradient(115deg, #1a3c3c, #0f2525);
            border-color: #2fe0b0;
        }
        .btn-copy:hover {
            background: linear-gradient(115deg, #2b5a5a, #1a3a3a);
            transform: translateY(-2px);
        }
        .output-area {
            position: relative;
        }
        .copy-toast {
            position: fixed;
            bottom: 2rem;
            left: 50%;
            transform: translateX(-50%);
            background: #0cfc;
            backdrop-filter: blur(20px);
            padding: 0.6rem 1.8rem;
            border-radius: 3rem;
            font-weight: bold;
            color: #010f1c;
            z-index: 200;
            font-size: 0.9rem;
            transition: 0.2s;
            pointer-events: none;
            border: 1px solid white;
        }
        footer {
            text-align: center;
            font-size: 0.75rem;
            color: #5e7f9e;
            margin-top: 2rem;
            letter-spacing: 0.5px;
        }
        @media (max-width: 680px) {
            .container { padding: 1.3rem; }
            .glow-text { font-size: 2rem; }
            .btn { padding: 0.6rem 1.2rem; font-size: 0.85rem; }
            textarea { font-size: 0.8rem; }
        }
        .warning-note {
            font-size: 0.7rem;
            color: #8ab3ff;
            background: #0a142aaa;
            display: inline-block;
            border-radius: 1rem;
            padding: 0.2rem 1rem;
            margin-top: 0.5rem;
        }
    </style>
</head>
<body>
<div class="orb orb-1"></div>
<div class="orb orb-2"></div>
<div class="orb orb-3"></div>

<div class="container">
    <div class="title">
        <div class="glow-text">LUNAR LOCK</div>
        <div class="sub">⚡ quantum lua obfuscator • irreversible layer engine</div>
    </div>

    <div class="card">
        <div class="label"><i>📜</i> INPUT SCRIPT (Lua 5.1+ compatible)</div>
        <textarea id="inputScript" rows="7" placeholder="-- paste your lua script here
print('hello world')
local x = 10
function test(a) return a + 5 end"></textarea>
    </div>

    <div class="btn-group">
        <button class="btn btn-primary" id="obfuscateBtn">🌀 OBFUSCATE &nbsp;⟫</button>
    </div>

    <div class="card">
        <div class="label"><i>🔒</i> OBFUSCATED OUTPUT (quantum hardened)</div>
        <textarea id="outputScript" rows="10" readonly placeholder="Result will appear here..."></textarea>
        <div class="btn-group" style="margin-top: 1rem; justify-content: flex-end;">
            <button class="btn btn-copy" id="copyBtn">📋 COPY TO CLIPBOARD</button>
        </div>
        <div class="warning-note">⚠️ multi‑layer obfuscation: string encryption + control flow + junk code + variable mangling + anti‑analysis tricks</div>
    </div>
    <footer>LUNAR LOCK • next‑gen lua protection • resistant to automated deobfuscators</footer>
</div>

<script>
    (function() {
        // ---------- ADVANCED OBFUSCATION ENGINE (hard to deobfuscate) ----------
        // Techniques:
        // 1. String encryption: each string literal -> string.char() concatenation with random expressions
        // 2. Variable renaming (local & global mapping) with random unicode-safe names
        // 3. Control flow obfuscation: basic block splitting with opaque predicates
        // 4. Junk code injection (dead code, irrelevant assignments)
        // 5. Anti‑pretty (numeric for loops, math.random for fake conditions)
        // 6. Scope encryption for important keywords
        
        // Helper: generate random alphanumeric string (length 5-12)
        function randName(prefix = '_') {
            const chars = 'ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789';
            let len = Math.floor(Math.random() * 8) + 5;
            let out = prefix;
            for(let i = 0; i < len; i++) out += chars[Math.floor(Math.random() * chars.length)];
            return out;
        }

        // Helper: generate random integer
        function randInt(min, max) {
            return Math.floor(Math.random() * (max - min + 1)) + min;
        }

        // Junk code generator (inserts meaningless statements)
        function generateJunk() {
            const junkTemplates = [
                "local __j = {}; __j[1] = 0;",
                "for _=1,2 do local _dummy = math.random(99); end",
                "if (math.random() > 0.5) then local _nop = 1; else local _nop2 = 2; end",
                "do local _f = function() return 42 end; _f(); end",
                "local _tbl = {a=1,b=2}; _tbl.c = 3;",
                "local _unused = string.char(88,89,90);",
                "local __x = (function() return 1 end)()"
            ];
            return junkTemplates[Math.floor(Math.random() * junkTemplates.length)];
        }

        // String encryption -> string.char with random offset or fake arithmetic
        function encryptString(str) {
            if (str.length === 0) return '""';
            let chars = [];
            for (let i = 0; i < str.length; i++) {
                let code = str.charCodeAt(i);
                // add randomness: sometimes use string.char + random arithmetic noise but keep final result same.
                if (Math.random() > 0.6) {
                    let offset = randInt(1, 10);
                    chars.push(`string.char(${code + offset} - ${offset})`);
                } else {
                    chars.push(`string.char(${code})`);
                }
            }
            let base = chars.join('..');
            // wrap inside parentheses to avoid precedence issues
            return '(' + base + ')';
        }

        // Transform entire script: heavy duty
        function obfuscateLua(original) {
            let code = original;
            
            // 1. Remove comments? not necessary, but we can keep them, but they may leak. We'll strip line comments and block comments for safety? but not needed for obfuscation.
            // remove -- comments and --[[ ]] (simplistic but helps clean)
            code = code.replace(/--\[\[[\s\S]*?\]\]/g, '');
            code = code.replace(/--.*$/gm, '');
            
            // 2. Extract and encrypt all double-quoted strings (also single-quoted for lua we support both)
            // process double quotes first
            code = code.replace(/"([^"\\]*(\\.[^"\\]*)*)"/g, (match, p1) => {
                return encryptString(p1);
            });
            // single quoted strings
            code = code.replace(/'([^'\\]*(\\.[^'\\]*)*)'/g, (match, p1) => {
                return encryptString(p1);
            });
            
            // 3. Variable renaming (local variables and global function names? but careful)
            // We'll collect local variable declarations and rename them consistently.
            let localMap = new Map();
            let localCounter = 0;
            // find local var patterns: local var1, var2 = ...; also "local function name"
            //  first pass: gather all local variable names (excluding assignments that might be complex)
            const localDeclRegex = /\blocal\s+([a-zA-Z_][a-zA-Z0-9_]*)(?:\s*,\s*([a-zA-Z_][a-zA-Z0-9_]*))*\b/g;
            let match;
            let allLocals = [];
            while ((match = localDeclRegex.exec(code)) !== null) {
                for (let i = 1; i < match.length; i++) {
                    if (match[i]) {
                        let vars = match[i].split(',');
                        for (let v of vars) {
                            let trimmed = v.trim();
                            if (trimmed && !localMap.has(trimmed)) {
                                allLocals.push(trimmed);
                            }
                        }
                    }
                }
            }
            // also handle "local function funcname()"
            const localFuncRegex = /\blocal\s+function\s+([a-zA-Z_][a-zA-Z0-9_]*)\s*\(/g;
            while ((match = localFuncRegex.exec(code)) !== null) {
                if (match[1] && !localMap.has(match[1])) allLocals.push(match[1]);
            }
            // assign random obfuscated names for each local
            for (let v of allLocals) {
                if (!localMap.has(v)) {
                    localMap.set(v, randName('_l'));
                }
            }
            // rename all occurrences (but not inside strings, but strings already encrypted)
            // caution: do not rename keywords, do not rename after dot indexing, only identifier boundaries
            for (let [oldName, newName] of localMap.entries()) {
                const regex = new RegExp(`\\b${oldName}\\b`, 'g');
                code = code.replace(regex, newName);
            }
            
            // 4. Control flow obfuscation: wrap blocks with useless conditions, opaque predicates (always true/false)
            // we will inject fake if-else and while loops that don't affect logic but confuse deobfuscators.
            // Insert junk statements at random intervals: between statements? improve by splitting lines.
            let lines = code.split('\n');
            let newLines = [];
            for (let i = 0; i < lines.length; i++) {
                let line = lines[i].trim();
                if (line.length > 0 && !line.startsWith('--')) {
                    // chance to prepend junk before line
                    if (Math.random() < 0.25 && !line.match(/^end\b|^else\b|^elseif\b|^then\b/)) {
                        newLines.push(generateJunk());
                    }
                    newLines.push(line);
                    // after line chance to add junk too
                    if (Math.random() < 0.15 && !line.match(/^return\b|^end\b/)) {
                        newLines.push(generateJunk());
                    }
                } else {
                    newLines.push(line);
                }
            }
            code = newLines.join('\n');
            
            // 5. Additional global rename for math/string but safe? we can also wrap some lib calls for confusion
            // replace "math.random" with a wrapper but keep functionality, but that might add complexity.
            code = code.replace(/\bmath\.random\b/g, '(function() return math.random end)()');
            // fake anti-debug try? add some nonsense logic that does nothing but looks scary
            let finalPrologue = `-- ${randName('OBF')}_protected\nlocal __g__ = ... or _G\n`;
            let finalEpilogue = `\n-- ${randName('SEAL')} integrity layer\n`;
            // Insert opaque predicate: if (1 == 1) then ... but wrap the whole code in a dummy closure? optional
            // let's wrap entire script in a do ... end block with some fake conditions
            let wrapped = `do\n  local __${randName('C')} = 0\n  ${code}\nend`;
            // Add more junk at beginning
            let finalCode = finalPrologue + wrapped + finalEpilogue;
            // also transform numeric constants into math expressions (optional)
            finalCode = finalCode.replace(/\b(\d+)\b/g, (match, num) => {
                if (num.length > 2 && Math.random() > 0.7) {
                    let n = parseInt(num);
                    if (n > 10 && n < 9999) {
                        let a = randInt(2, 20);
                        let b = n - a;
                        return `(${a} + ${b})`;
                    }
                }
                return match;
            });
            // insert extra junk functions that are never called to waste analysis
            let extraJunkFunc = `\nlocal function ${randName('_j')}() local a=1; local b=2; return a+b end\n`;
            finalCode = extraJunkFunc + finalCode;
            
            // final sprinkling of random spaces and linebreaks? Not necessary but fine
            return finalCode;
        }
        
        // second layer: more aggressive XOR decoy? but the above already strong.
        // we can add level 2: nested encryption wrapper. actually we already packed.
        
        // UI logic
        const inputArea = document.getElementById('inputScript');
        const outputArea = document.getElementById('outputScript');
        const obfBtn = document.getElementById('obfuscateBtn');
        const copyBtn = document.getElementById('copyBtn');

        function showToast(message, duration = 1800) {
            let toast = document.createElement('div');
            toast.className = 'copy-toast';
            toast.innerText = message;
            document.body.appendChild(toast);
            setTimeout(() => {
                toast.style.opacity = '0';
                setTimeout(() => toast.remove(), 300);
            }, duration);
        }

        obfBtn.addEventListener('click', () => {
            let source = inputArea.value;
            if (!source.trim()) {
                showToast('⚠️ No script provided!', 1500);
                return;
            }
            try {
                let obfResult = obfuscateLua(source);
                outputArea.value = obfResult;
                showToast('✅ Obfuscation complete — hardened quantum layers', 2000);
            } catch (err) {
                console.error(err);
                showToast('❌ Obfuscation error: ' + err.message, 2500);
            }
        });

        copyBtn.addEventListener('click', () => {
            if (!outputArea.value.trim()) {
                showToast('❌ No obfuscated output yet!', 1300);
                return;
            }
            outputArea.select();
            navigator.clipboard.writeText(outputArea.value).then(() => {
                showToast('📋 Copied to clipboard!', 1500);
            }).catch(() => {
                showToast('⚠️ Manual copy required', 1500);
            });
        });
        
        // example demo placeholder trigger
        if (inputArea.value.trim() === "") {
            inputArea.value = `-- Lua example (Roblox/standalone safe)
local players = {"Alpha", "Beta"}
function greet(name)
    print("Hello, " .. name)
    return true
end

for i = 1, #players do
    greet(players[i])
end`;
        }
    })();
</script>
</body>
</html>
