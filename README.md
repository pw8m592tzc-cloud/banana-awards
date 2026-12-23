# banana-awards

<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Банана премия</title>

<style>
* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}

:root {
    --blue: #426184;
    --gold: #d7b46b;
    --gold-dark: #ad8747;
    --cream: #fff8eb;
    --border: #e5cb9a;
}

body {
    min-height: 100vh;
    padding: 22px 12px 40px;
    font-family: Georgia, "Times New Roman", serif;
    color: var(--blue);
    background:
        linear-gradient(rgba(205,220,239,.35),rgba(205,220,239,.48)),
        url("background.webp") center top / cover fixed;
    background-color: #cbd9ed;
}

.wrapper {
    max-width: 650px;
    width: 100%;
    margin: auto;
}

.header {
    position: relative;
    text-align: center;
    padding: 25px 12px 20px;
    margin-bottom: 22px;
    background: linear-gradient(180deg,#fff9e9,#f7e7c9);
    border: 4px double var(--gold);
    border-radius: 65px 65px 35px 35px;
    box-shadow: 0 5px 0 #b89a65, 0 8px 25px #536c8a35;
}

.crown {
    font-size: 36px;
    line-height: 1;
    margin-bottom: 7px;
    color: #d0a74e;
}

.header h1 {
    font-size: clamp(26px,6vw,39px);
    font-weight: 900;
    color: #355476;
    letter-spacing: 1px;
    text-shadow: 0 1px #fff;
}

.header .decoration {
    margin-top: 8px;
    color: #c7a86c;
    font-size: 20px;
    letter-spacing: 5px;
}

.nomination {
    position: relative;
    background: linear-gradient(145deg,#fffdf7,#f9efdf);
    border: 3px double var(--gold);
    border-radius: 27px;
    padding: 17px 13px 19px;
    margin-bottom: 15px;
    box-shadow:
        0 4px 0 #c5a36b,
        0 7px 17px rgba(48,68,99,.13);
}

.nomination::before {
    content: "";
    position: absolute;
    inset: 5px;
    border: 1px solid #ead8b7;
    border-radius: 21px;
    pointer-events: none;
}

.nomination-title {
    position: relative;
    text-align: center;
    color: #385879;
    font-size: clamp(18px,4vw,23px);
    font-weight: 900;
    margin-bottom: 15px;
    padding-bottom: 10px;
    border-bottom: 1px solid #dfc58e;
}

.nomination-title::before {
    content: "🍌";
    font-size: 17px;
    margin-right: 7px;
}

.candidates {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 8px;
    position: relative;
}

.candidate {
    font-family: inherit;
    border: 1.5px solid #b7c8df;
    background: linear-gradient(180deg,#f6f9ff,#dce7f5);
    color: #314e70;
    border-radius: 30px;
    padding: 8px 15px;
    font-size: 15px;
    font-weight: 700;
    box-shadow: 0 2px 4px #647b9820;
    cursor: pointer;
    transition: .18s;
}

.candidate:hover:not(:disabled) {
    background: #e3edfa;
    border-color: #849fbe;
    transform: translateY(-2px);
}

.candidate.selected {
    background: linear-gradient(180deg,#fff2bd,#f3d982);
    border: 2px solid #d2a84e;
    color: #75541d;
    box-shadow: 0 2px 6px #b58d4530;
}

.candidate.voted {
    background: linear-gradient(180deg,#e5f1d6,#cfe4b7);
    border: 2px solid #a1bc7d;
    color: #456536;
    cursor: default;
    opacity: 1;
}

.candidate:disabled {
    cursor: not-allowed;
    opacity: .48;
}

.candidate.voted:disabled {
    opacity: 1;
}

.vote-button {
    display: block;
    margin: 17px auto 0;
    padding: 11px 29px;
    border: 3px double #b78b3f;
    border-radius: 35px;
    background: linear-gradient(180deg,#ffedb2,#f4d276);
    color: #5d451d;
    font-family: inherit;
    font-size: 17px;
    font-weight: 900;
    cursor: pointer;
    box-shadow: 0 4px 0 #c29b50, 0 5px 10px #9b7c4130;
    transition: .15s;
}

.vote-button:hover:not(:disabled) {
    background: linear-gradient(180deg,#fff3c9,#f8df96);
    transform: translateY(-2px);
}

.vote-button:active:not(:disabled) {
    transform: translateY(3px);
    box-shadow: none;
}

.vote-button:disabled {
    display: none;
}

.vote-message {
    text-align: center;
    font-size: 14px;
    font-weight: bold;
    color: #66834c;
    margin-top: 12px;
}

.footer {
    text-align: center;
    margin-top: 20px;
    padding: 13px;
    border: 3px double var(--gold);
    border-radius: 30px;
    background: linear-gradient(180deg,#fff9ed,#f5e7d2);
    color: #4a6382;
    font-weight: bold;
    font-size: 15px;
    box-shadow: 0 4px 0 #c3a26d;
}

.footer span {
    margin: 0 7px;
}

@media(max-width:500px) {
    body {
        padding: 13px 8px 30px;
        background-attachment: scroll;
    }

    .header {
        padding: 20px 8px;
        border-radius: 40px 40px 25px 25px;
    }

    .nomination {
        padding: 15px 9px;
        border-radius: 23px;
    }

    .candidate {
        font-size: 14px;
        padding: 8px 12px;
    }

    .nomination-title {
        font-size: 19px;
    }
}
</style>
</head>

<body>

<div class="wrapper">

    <header class="header">
        <div class="crown">♕</div>
        <h1>🍌 БАНАНА ПРЕМИЯ 🍌</h1>
        <div class="decoration">────── ✧ ──────</div>
    </header>

    <main id="app"></main>

    <footer class="footer">
        <span>🍌</span>
        Один голос на каждую номинацию
        <span>🍌</span>
    </footer>

</div>

<script>
(() => {

const nominations = [
{
    title:"БАНАНА КИНГ",
    candidates:["Ян","Голод","Реммао","Люцифер","Рам","Дин","Ашриэль","Малек","Виктор"]
},
{
    title:"БАНАНА КВИН",
    candidates:["Мирайя","Агата","Фелония","Деви","Элис","Эва","Хлоэ","Лэйн","Надин","Тисс","Виксария","Рахиль"]
},
{
    title:"АДМИН ГОДА",
    candidates:["Голод","Мирайя","Ашриэль","Лэйн","Элис"]
},
{
    title:"МЕМ ГОДА",
    candidates:["Рам","Фелония","Мирайя","Ашриэль","Люцифер","Элис","Голод","Деви","Лэйн"]
},
{
    title:"КОМФОРТИК ГОДА",
    candidates:["Тиффани","Деви","Виктор","Рахиль","Ян","Агата","Надин"]
},
{
    title:"ЗЛЮКА ГОДА",
    candidates:["Элис","Мирайя","Люцифер","Эва","Дин","Лэйн"]
},
{
    title:"АССОЦИАТОР ГОДА",
    candidates:["Эва","Дин","Рам","Тиффани","Элис","Хлоэ","Ян","Лэйн"]
},
{
    title:"БРАК ГОДА",
    candidates:["Рам и Деви","Голод и Реммао","Элис и Ашриэль","Лэйн и Эва","Реджина и Дин"]
},
{
    title:"АКТИВ ГОДА",
    candidates:["Агата","Фелония","Реммао","Деви","Рам","Люцифер"]
}
];

let votes = {};
let selections = {};

try {
    const saved = JSON.parse(localStorage.getItem("banana_votes"));
    if (saved && typeof saved === "object" && !Array.isArray(saved)) {
        votes = saved;
    }
} catch(e) {
    votes = {};
}

function saveVotes() {
    try {
        localStorage.setItem("banana_votes", JSON.stringify(votes));
    } catch(e) {}
}

const app = document.getElementById("app");

function render() {
    app.innerHTML = "";

    nominations.forEach((nom, idx) => {

        const block = document.createElement("section");
        block.className = "nomination";

        const title = document.createElement("div");
        title.className = "nomination-title";
        title.textContent = nom.title;

        const candidates = document.createElement("div");
        candidates.className = "candidates";

        const alreadyVoted = votes[idx];
        const selected = selections[idx];

        nom.candidates.forEach(candidate => {

            const btn = document.createElement("button");
            btn.type = "button";
            btn.className = "candidate";
            btn.textContent = candidate;

            if (alreadyVoted) {
                btn.disabled = true;

                if (alreadyVoted === candidate) {
                    btn.classList.add("voted");
                }
            } else {
                if (selected === candidate) {
                    btn.classList.add("selected");
                }

                btn.addEventListener("click", () => {
                    if (votes[idx]) return;

                    selections[idx] = candidate;
                    render();
                });
            }

            candidates.appendChild(btn);
        });

        block.appendChild(title);
        block.appendChild(candidates);

        if (!alreadyVoted) {
            const voteButton = document.createElement("button");
            voteButton.type = "button";
            voteButton.className = "vote-button";
            voteButton.textContent = "🍌 Проголосовать 🍌";
            voteButton.disabled = !selected;

            voteButton.addEventListener("click", () => {
                if (votes[idx] || !selections[idx]) return;

                votes[idx] = selections[idx];
                delete selections[idx];

                saveVotes();
                render();
            });

            block.appendChild(voteButton);
        }

        const message = document.createElement("div");
        message.className = "vote-message";

        if (alreadyVoted) {
            message.textContent = "✓ Ваш голос: " + alreadyVoted;
        } else if (selected) {
            message.textContent = "Вы выбрали: " + selected;
        }

        block.appendChild(message);
        app.appendChild(block);
    });
}

render();

})();
</script>

</body>
</html>

