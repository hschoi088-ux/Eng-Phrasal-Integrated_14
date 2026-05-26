
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>스피드 영어 퀴즈 (Week 13~16)</title>
    <style>
        body { font-family: 'Pretendard', -apple-system, BlinkMacSystemFont, system-ui, Roboto, sans-serif; background-color: #f0f4f8; color: #333; display: flex; justify-content: center; align-items: center; min-height: 100vh; margin: 0; padding: 20px; box-sizing: border-box; }
        .container { background: white; padding: 30px; border-radius: 16px; box-shadow: 0 10px 30px rgba(0,0,0,0.08); max-width: 650px; width: 100%; }
        h1 { text-align: center; margin-bottom: 20px; color: #1e293b; font-size: 26px; }
        .week-tabs { display: flex; gap: 10px; margin-bottom: 25px; border-bottom: 2px solid #e2e8f0; padding-bottom: 10px; justify-content: center; flex-wrap: wrap; }
        .week-tab { padding: 10px 16px; border: none; background: none; font-size: 15px; font-weight: bold; color: #94a3b8; cursor: pointer; border-radius: 8px; transition: all 0.2s; }
        .week-tab.active { background-color: #e0f2fe; color: #0284c7; }
        .week-tab:hover:not(.active):not(:disabled) { background-color: #f1f5f9; }
        .week-tab:disabled { cursor: not-allowed; opacity: 0.5; }
        .category-section { margin-bottom: 25px; background: #f8fafc; padding: 20px; border-radius: 12px; border: 1px solid #e2e8f0; }
        .category-title { font-size: 18px; font-weight: bold; color: #334155; margin-top: 0; margin-bottom: 15px; display: flex; align-items: center; gap: 8px; }
        .flavor-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 15px; }
        @media (max-width: 480px) { .flavor-grid { grid-template-columns: 1fr; } }
        .flavor-btn { background: white; border: 2px solid #cbd5e1; border-radius: 10px; padding: 15px; text-align: left; cursor: pointer; transition: all 0.2s ease; }
        .flavor-btn:hover { border-color: #3b82f6; box-shadow: 0 4px 12px rgba(59, 130, 246, 0.15); transform: translateY(-2px); }
        .flavor-title { font-size: 16px; font-weight: bold; display: block; margin-bottom: 6px; }
        .flavor-desc { font-size: 13px; color: #64748b; line-height: 1.4; word-break: keep-all; }
        .t-easy { color: #10b981; } .t-hard { color: #ef4444; }
        .hidden { display: none !important; }
        #quiz-area { display: flex; flex-direction: column; gap: 20px; }
        #question-counter { font-size: 15px; color: #64748b; font-weight: bold; text-align: center;}
        .question-box { font-size: 22px; font-weight: bold; word-break: keep-all; line-height: 1.5; background: #f8fafc; padding: 30px 20px; border-radius: 12px; border: 2px dashed #cbd5e1; cursor: pointer; transition: background 0.2s; text-align: center; }
        .question-box:hover { background: #e2e8f0; }
        .question-box::after { content: "(클릭하여 정답 확인)"; font-size: 13px; color: #94a3b8; display: block; margin-top: 10px; font-weight: normal; }
        .answer-box { background: #ecfdf5; padding: 25px 20px; border-radius: 12px; border: 1px solid #a7f3d0; text-align: left; }
        .en-text { font-size: 22px; color: #059669; font-weight: bold; margin-bottom: 15px; line-height: 1.4; word-break: keep-all;}
        .meta-info { font-size: 14px; color: #475569; margin-bottom: 5px; background: #fff; display: inline-block; padding: 4px 10px; border-radius: 20px; border: 1px solid #e2e8f0; }
        .meaning-info { font-size: 15px; color: #b45309; margin-bottom: 15px; background: #fef3c7; padding: 8px 12px; border-radius: 8px; font-weight: 500;}
        .controls { display: flex; justify-content: space-between; align-items: center; margin-top: 10px; flex-wrap: wrap; gap: 10px;}
        .left-controls { display: flex; gap: 10px; }
        .btn { padding: 10px 20px; border: none; border-radius: 8px; cursor: pointer; font-weight: bold; font-size: 15px; transition: 0.2s;}
        .btn-tts { background-color: #8b5cf6; color: white; display: flex; align-items: center; gap: 5px; }
        .btn-tts:hover { background-color: #7c3aed; }
        .btn-star { background-color: #e2e8f0; color: #475569; }
        .btn-star.active { background-color: #fef08a; color: #ca8a04; border: 1px solid #fde047; }
        .btn-next { background-color: #10b981; color: white; }
        .btn-next:hover { background-color: #059669; }
        .btn-finish { background-color: #3b82f6; color: white; width: 100%; padding: 15px; font-size: 16px; margin-top: 10px; }
        .btn-finish:hover { background-color: #2563eb; }
        .btn-home { background-color: #64748b; color: white; width: 100%; padding: 15px; font-size: 16px; margin-top: 20px;}
        .btn-home:hover { background-color: #475569; }
        #review-area { display: flex; flex-direction: column; gap: 15px; }
        .review-card { background: #fff; border: 1px solid #e2e8f0; border-radius: 10px; padding: 15px; box-shadow: 0 2px 5px rgba(0,0,0,0.05); text-align: left;}
        .review-ko { font-size: 16px; font-weight: bold; color: #334155; margin-bottom: 8px; }
        .review-en { font-size: 18px; font-weight: bold; color: #059669; margin-bottom: 8px; }
        .review-empty { text-align: center; padding: 40px 20px; font-size: 18px; color: #10b981; font-weight: bold; background: #ecfdf5; border-radius: 12px;}
    </style>
</head>
<body>

<div class="container">
    <h1 id="main-title">🚀 스피드 영어 퀴즈</h1>
    <div id="mode-selection">
        <div class="week-tabs">
            <button class="week-tab" onclick="setWeek(13, this)">Week 13</button>
            <button class="week-tab active" onclick="setWeek(14, this)">Week 14</button>
            <button class="week-tab" disabled>Week 15 (준비중)</button>
            <button class="week-tab" disabled>Week 16 (준비중)</button>
            <button class="week-tab" onclick="setWeek('all', this)">Week 13~14 누적</button>
        </div>
        <div class="category-section">
            <h3 class="category-title">🧩 구동사 (Phrasal Verbs)</h3>
            <div class="flavor-grid">
                <button class="flavor-btn" onclick="startQuiz('phrasal-easy')"><span class="flavor-title t-easy">🟢 순한맛</span><span class="flavor-desc">구동사 의미별로 짧고 쉬운 문장들이 선별해서 담겨있음</span></button>
                <button class="flavor-btn" onclick="startQuiz('phrasal-hard')"><span class="flavor-title t-hard">🔴 매운맛</span><span class="flavor-desc">전체 예문에서 선별됨</span></button>
            </div>
        </div>
        <div class="category-section">
            <h3 class="category-title">🗣️ 영어회화 (Conversation)</h3>
            <div class="flavor-grid">
                <button class="flavor-btn" onclick="startQuiz('conv-easy')"><span class="flavor-title t-easy">💬 순한맛</span><span class="flavor-desc">'대표문장'과 '교재1'만 담고 있음</span></button>
                <button class="flavor-btn" onclick="startQuiz('conv-hard')"><span class="flavor-title t-hard">🔥 매운맛</span><span class="flavor-desc">전체 예문에서 선별됨</span></button>
            </div>
        </div>
    </div>
    <div id="quiz-area" class="hidden">
        <div id="question-counter">문제 1 / 7</div>
        <div class="question-box" id="ko-box" onclick="showAnswer()"><span id="ko-text">한국어 문장</span></div>
        <div class="answer-box hidden" id="answer-section">
            <div class="meta-info" id="source-info">출처</div>
            <div class="en-text" id="en-text">English Answer</div>
            <div class="meaning-info hidden" id="meaning-info">의미</div>
            <div class="controls">
                <div class="left-controls"><button class="btn btn-tts" onclick="playTTS()">🔊 듣기</button><button class="btn btn-star" id="btn-star" onclick="toggleStar()">⭐ 어려워요</button></div>
                <button class="btn btn-next" id="btn-next" onclick="nextQuestion()">다음 문제 ➡</button>
            </div>
        </div>
        <button class="btn btn-finish hidden" id="btn-finish" onclick="showReview()">결과 보기 (오답 노트) 📝</button>
    </div>
    <div id="review-area" class="hidden">
        <h2 style="text-align: center; color: #1e293b; margin-top:0;">⭐ 나의 오답 노트</h2>
        <p style="text-align: center; color: #64748b; font-size: 14px; margin-top:-10px;">어려웠던 문장들을 다시 확인해 보세요!</p>
        <div id="review-list"></div>
        <button class="btn btn-home" onclick="resetToHome()">🏠 처음으로 돌아가기</button>
    </div>
</div>

<script>
    let currentWeekFilter = 14;
    function setWeek(week, btn) {
        if (week === 'all') currentWeekFilter = 'all';
        else currentWeekFilter = parseInt(week);
        document.querySelectorAll('.week-tab').forEach(el => el.classList.remove('active'));
        btn.classList.add('active');
    }

    // 📌 구동사 Week 13~14 의미 매핑
    const meanings = {
        // Week 13
        "mess around_1": "mess around: (고장 날 위험이 있는 사물을) 자꾸 만지작거리다",
        "mess around_2": "mess around: (해야 할 일을 안 하고) 빈둥거리며 시간을 보내다",
        "mess around_3": "mess around: (진지하지 않게 가벼운 태도로) 장난치다",
        "mess around_4": "mess around: (이성과 진지하지 않은 관계를 맺으며) 시간을 허비하다",
        "mess up_1": "mess up: (실수를 저질러 상황을) 망치다",
        "mess up_2": "mess up: (깔끔했던 것을 지저분하게) 엉망으로 만들다",
        "mess with_1": "mess with: (커피 등이 수면 등에) 안 좋은 영향을 미치다, 방해하다",
        "mess with_2": "mess with: (트러블을 피하기 위해 특정인과) 더는 엮이지 않다",
        "mess with_3": "mess with: (상대를 골탕 먹이려고 장난삼아) 놀리다",
        "mess with_4": "mess with: (남의 물건이나 설정을 부주의하게 만져서) 망가뜨리다",
        "mess with_5": "mess with: (화난 사람을) 괜히 자극하다, 건드리다",
        "miss out_1": "miss out: (남들은 다 누리는) 좋은 기회나 즐거움을 놓치다",
        "move on_1": "move on: (한 장소에서 머물다가 다른 장소로) 이동하다",
        "move on_2": "move on: (하던 일을 마치고 다음 단계/질문으로) 넘어가다",
        "move on_3": "move on: (이별 후 상처를 잊고) 새로운 출발을 하다",
        "move on_4": "move on: (과거의 팬이나 지지자가) 이미 마음이 떠나버리다",
        
        // Week 14
        "pass for_1": "pass for: (실제와 달라도 겉보기에) ~으로 통하다, 믿어지다",
        "pass for_2": "pass for: (의도적으로) ~인 척하다, 위장하다",
        "pass up_1": "pass up: (아깝지만 불가피한 상황 때문에) 기회를 거절하다, 포기하다",
        "pick up_1": "pick up: (바닥에 있는 것을 손으로) 집어 올리다",
        "pick up_2": "pick up: (차에 태우기 위해 특정 장소로) 마중 나가다, 태우다",
        "pick up_3": "pick up: (집에 오는 길에 가벼운 물건을) 사 오다",
        "pick up_4": "pick up: (타인의 말투나 습관 등을 무의식적으로) 닮게 되다, 배우다",
        "pick up_5": "pick up: (중단되었던 대화나 일을) 멈춘 지점부터 다시 시작하다",
        "pick up on_1": "pick up on: (남들은 모르는 미묘한 변화나 뉘앙스를) 알아차리다",
        "pull off_1": "pull off: (몸에 꽉 끼는 옷 등을) 힘들게 벗다, 떼어내다",
        "pull off_2": "pull off: (소화하기 힘든 패션 등을) 멋지게 소화해 내다",
        "pull off_3": "pull off: (모두가 불가능하다고 여긴 일을) 성공시키다, 해내다"
    };

    // 1. 구동사 순한맛 (Week 13~14)
    const phrasalEasy = [
        // Week 13
        { week: 13, ko: "휴대폰 그만 만지작거려.", en: "Stop messing around with your phone.", source: "Day 061 순한맛", meaning: meanings["mess around_1"] },
        { week: 13, ko: "비디오 게임을 하면서 계속 빈둥거리네요.", en: "My son keeps messing around with video games when he should be studying for his exams.", source: "Day 061 순한맛", meaning: meanings["mess around_2"] },
        { week: 13, ko: "그냥 장난친 거라고.", en: "I was just trying to mess around.", source: "Day 061 순한맛", meaning: meanings["mess around_3"] },
        { week: 13, ko: "이제 여러 이성을 만나는 것도 지겹습니다.", en: "I am tired of messing around.", source: "Day 061 순한맛", meaning: meanings["mess around_4"] },
        { week: 13, ko: "공연 때 대사 몇 개를 잘못 말했지 뭐야.", en: "During the play, I messed up several of my lines.", source: "Day 062 순한맛", meaning: meanings["mess up_1"] },
        { week: 13, ko: "그가 취소하는 바람에 제 스케줄 전체가 꼬여 버렸습니다.", en: "His cancellation has messed up my whole schedule.", source: "Day 062 순한맛", meaning: meanings["mess up_2"] },
        { week: 13, ko: "늦은 시간에 커피 마시지 말아야겠어; 수면에 방해가 돼.", en: "I have to stop drinking coffee late; it messes with my sleep.", source: "Day 063 순한맛", meaning: meanings["mess with_1"] },
        { week: 13, ko: "더 이상 Brandon이랑은 엮이기 싫어.", en: "I don’t mess with Brandon anymore.", source: "Day 063 순한맛", meaning: meanings["mess with_2"] },
        { week: 13, ko: "그냥 한 말이야.", en: "I was just messing with you.", source: "Day 063 순한맛", meaning: meanings["mess with_3"] },
        { week: 13, ko: "이봐, 내 카메라 설정 건드린 거야?", en: "Hey, did you mess with the settings on my camera?", source: "Day 063 순한맛", meaning: meanings["mess with_4"] },
        { week: 13, ko: "주방에 있는 분은 건드리면 안 된다는 걸 알게 되었어요.", en: "I learned the hard way not to mess with kitchen staff.", source: "Day 063 순한맛", meaning: meanings["mess with_5"] },
        { week: 13, ko: "이건 너무 중요한 기회야! 절대로 그냥 보내지 않을 거야.", en: "This is a huge chance! I’m not going to miss out on it.", source: "Day 064 순한맛", meaning: meanings["miss out_1"] },
        { week: 13, ko: "저녁 먹고, 조용한 와인바로 이동해서 몇 시간 동안 이야기를 나누었어.", en: "We had dinner and moved on to a quiet wine bar where we talked for hours.", source: "Day 065 순한맛", meaning: meanings["move on_1"] },
        { week: 13, ko: "답을 모르겠으면, 다음 문제로 넘어갔다가 다시 풀어 봐.", en: "Move on and try again when you’ve finished the easier ones.", source: "Day 065 순한맛", meaning: meanings["move on_2"] },
        { week: 13, ko: "전 남자 친구를 굉장히 빨리 잊는 것 같아.", en: "I guess she moves on really fast.", source: "Day 065 순한맛", meaning: meanings["move on_3"] },
        { week: 13, ko: "스캔들 이후에 그의 팬 중 많은 이들의 마음이 이미 떠난 상태다.", en: "Following the scandal, many of his fans have already moved on.", source: "Day 065 순한맛", meaning: meanings["move on_4"] },
        
        // Week 14
        { week: 14, ko: "재미 교포라고 해도 믿을 것이다.", en: "He can pass for a Korean-American.", source: "Day 066 순한맛", meaning: meanings["pass for_1"] },
        { week: 14, ko: "그는 정상적인 은행원인 척 거짓 삶을 살았다.", en: "He was living his life, passing for a normal banker and husband.", source: "Day 066 순한맛", meaning: meanings["pass for_2"] },
        { week: 14, ko: "세일하는 걸 그냥 지나칠 수가 없었다.", en: "I couldn’t pass up (on) the sale.", source: "Day 067 순한맛", meaning: meanings["pass up_1"] },
        { week: 14, ko: "원두는 쏟으면 줍기가 번거롭다.", en: "Coffee beans are a hassle to pick up if you spill them.", source: "Day 068 순한맛", meaning: meanings["pick up_1"] },
        { week: 14, ko: "내가 회사로 태우러 갈게.", en: "I will pick you up from work.", source: "Day 068 순한맛", meaning: meanings["pick up_2"] },
        { week: 14, ko: "집에 가는 길에 저녁거리 좀 사 갈게.", en: "I’ll pick up something for dinner on my way home.", source: "Day 068 순한맛", meaning: meanings["pick up_3"] },
        { week: 14, ko: "그분들 때문에 그렇게 표현하게 된 것 같아요.", en: "I think I picked up that expression from the Canadians in my office.", source: "Day 068 순한맛", meaning: meanings["pick up_4"] },
        { week: 14, ko: "어제 마친 부분부터 다시 이야기할까요?", en: "Let’s pick up where we left off yesterday.", source: "Day 068 순한맛", meaning: meanings["pick up_5"] },
        { week: 14, ko: "민지는 생각보다 빠르게 언어의 뉘앙스를 알아차리더군요.", en: "Minji picked up on the nuances of the language faster than expected.", source: "Day 069 순한맛", meaning: meanings["pick up on_1"] },
        { week: 14, ko: "청바지 벗는 게 쉽지 않다.", en: "I have a hard time pulling my jeans off after a big dinner.", source: "Day 070 순한맛", meaning: meanings["pull off_1"] },
        { week: 14, ko: "나는 소화하기 어렵다.", en: "I can’t pull it off.", source: "Day 070 순한맛", meaning: meanings["pull off_2"] },
        { week: 14, ko: "할 수 있겠어?", en: "Do you think you can pull it off?", source: "Day 070 순한맛", meaning: meanings["pull off_3"] }
    ];

    // 2. 구동사 매운맛 (Week 13~14)
    const phrasalHard = [
        // Week 13
        { week: 13, ko: "아빠가 쓰는 공구들 가지고 장난 그만 좀 쳐! 위험한 것들이 있단 말이야.", en: "Don’t mess around with your dad’s tools! Some of them are dangerous.", source: "Day 061 교재1", meaning: meanings["mess around_1"] },
        { week: 13, ko: "제가 음악가는 아니지만 시간이 날 때면 드럼을 가지고 노는 걸 좋아합니다.", en: "I’m not a musician, but I like to mess around with the drums when I can.", source: "Day 061 교재1", meaning: meanings["mess around_1"] },
        { week: 13, ko: "오후 내내 보고서 마무리는 안 하고 휴대폰 하는 데 시간을 허비했다.", en: "I spent the whole afternoon messing around with my phone instead of finishing my report.", source: "Day 061 교재1", meaning: meanings["mess around_2"] },
        { week: 13, ko: "미안해. (네) 기분 상하게 할 의도는 없었어. 그냥 장난친 거라고.", en: "I’m sorry. I didn’t mean for you to take that as an insult. I was just trying to mess around.", source: "Day 061 교재1", meaning: meanings["mess around_3"] },
        { week: 13, ko: "그 둘은 그냥 재미로 만나는 거야. 둘 다 당장은 사귄다는 걸 알릴 마음이 없어.", en: "They’re just messing around; neither of them is planning on making it official anytime soon.", source: "Day 061 교재1", meaning: meanings["mess around_4"] },
        { week: 13, ko: "휴대폰 그만 만지작거려. 이제 자러 가야 할 시간이야.", en: "Stop messing around with your phone. It’s time to go to bed.", source: "Day 061 교재1", meaning: meanings["mess around_1"] },
        { week: 13, ko: "제 아들이 시험공부를 해야 함에도 비디오 게임을 하면서 계속 빈둥거리네요.", en: "My son keeps messing around with video games when he should be studying for his exams.", source: "Day 061 교재1", meaning: meanings["mess around_2"] },
        { week: 13, ko: "Andrew, 동생 좀 그만 놀리렴. 또 한 번 울리면 아빠한테 이른다.", en: "Stop messing around with your brother, Andrew. If you make him cry again, I’m telling your dad.", source: "Day 061 교재1", meaning: meanings["mess around_3"] },
        { week: 13, ko: "이제 여러 이성을 만나는 것도 지겹습니다. 정착해서 몇 년 안에 결혼하고 싶네요.", en: "I am tired of messing around. I want to settle down and get married within the next few years.", source: "Day 061 교재1", meaning: meanings["mess around_4"] },
        { week: 13, ko: "너희들 그룹 프로젝트 마무리하는 데 얼마나 걸렸어?", en: "How long did it take for you guys to finish the group project?", source: "Day 061 교재2", meaning: null },
        { week: 13, ko: "10시간 정도. 근데 계속해서 작업을 한 건 아니야. 끝나갈 무렵에는 슬슬 놀면서 했어.", en: "About 10 hours, but it wasn’t like we were working the whole time. Near the end, we were pretty much just messing around.", source: "Day 061 교재2", meaning: meanings["mess around_2"] },
        { week: 13, ko: "정말 이 머리 스타일 나한테 안 어울리는 거 같아? 여자 친구는 귀엽다고 했거든.", en: "Do you really think this hairstyle looks bad on me? My girlfriend said it looks cute.", source: "Day 061 교재2", meaning: null },
        { week: 13, ko: "아니야. 그냥 농담한 거야. 귀여워.", en: "No. I was just messing around. It’s cute.", source: "Day 061 교재2", meaning: meanings["mess around_3"] },
        { week: 13, ko: "이제 더 이상 이런 연애 안 할래. 나랑 결혼 안 할 거면 우리 끝내자.", en: "I am done messing around. If you are not going to marry me, then we are through.", source: "Day 061 교재2", meaning: meanings["mess around_4"] },
        { week: 13, ko: "내가 결혼을 원하지 않는다고 해서 집중을 안 하는 건 아니잖아. 결혼하지 않고도 서로에게 충실할 수는 없을까?", en: "Just because I don’t want to get married, that doesn’t mean I’m messing around. Can’t we be committed to each other without making things official?", source: "Day 061 교재2", meaning: meanings["mess around_4"] },
        { week: 13, ko: "자, 이제 신년도 되었으니 나쁜 습관 세 가지를 고치기로 결심했다.", en: "Well, it’s the start of a new year, and I’ve decided to work on three of my bad habits.", source: "Day 061 교재3", meaning: null },
        { week: 13, ko: "우선 나는 회사에 제시간에 출근하는 것을 정말 못한다.", en: "First of all, I’m terrible at getting to work on time.", source: "Day 061 교재3", meaning: null },
        { week: 13, ko: "늦는 경우가 많아서 이 때문에 여러 번 지적을 받았다.", en: "I’m usually late and have been reprimanded multiple times because of it.", source: "Day 061 교재3", meaning: null },
        { week: 13, ko: "솔직히 출근하기가 너무 싫어서 출근 전에 30분 정도 뭉그적거리는 버릇이 있다.", en: "Honestly, before leaving for work, I tend to mess around for like 30 minutes because I just don’t want to go.", source: "Day 061 교재3", meaning: meanings["mess around_2"] },
        { week: 13, ko: "두 번째로 여가 시간을 좀 더 효과적으로 보낼 필요가 있다.", en: "Second, I need to use my free time more effectively.", source: "Day 061 교재3", meaning: null },
        { week: 13, ko: "최근에는 퇴근 후에 아무 생각 없이 유튜브를 보거나 SNS를 하게 된다.", en: "Lately, when I get home from work, I just end up mindlessly watching YouTube or checking social media.", source: "Day 061 교재3", meaning: null },
        { week: 13, ko: "이런 무의미한 시간을 좀 더 나은 사람이 될 수 있는 취미에 쓰면 더 좋다는 것을 알고 있다. 하지만 노력을 해도 잘 안된다.", en: "I know my time could be better spent on hobbies that make me a better person, but I just can’t get myself to do them.", source: "Day 061 교재3", meaning: null },
        { week: 13, ko: "마지막으로 제때 취침을 해야겠다.", en: "Last, I’m going to start going to bed on time.", source: "Day 061 교재3", meaning: null },
        { week: 13, ko: "수면 부족으로 건강이 나빠지고 있다.", en: "A lack of sleep has been taking a toll on my health.", source: "Day 061 교재3", meaning: null },
        { week: 13, ko: "공연 때 대사 몇 개를 잘못 말했지 뭐야.", en: "During the play, I messed up several of my lines.", source: "Day 062 교재1", meaning: meanings["mess up_1"] },
        { week: 13, ko: "올림픽에서는 설사 실수를 하더라도 아무 일 없었다는 듯 행동해야 해.", en: "When you mess up in the Olympics, you’re supposed to act gracefully about it.", source: "Day 062 교재1", meaning: meanings["mess up_1"] },
        { week: 13, ko: "내가 제일 좋아하는 음식이 프라이드치킨인데, 먹을 때마다 속이 뒤집어진다는 점이 문제야.", en: "My favorite food is fried chicken, but it messes up my stomach every time.", source: "Day 062 교재1", meaning: meanings["mess up_2"] },
        { week: 13, ko: "연습하는 동안 계속 이 춤 동작을 실수하게 된다. 이번 주말 무대에서도 내가 실수할까 봐 우리 팀원들이 걱정하고 있다.", en: "I keep messing up this particular dance move during practice. My team is getting worried that I might mess up on stage this weekend, too.", source: "Day 062 교재1", meaning: meanings["mess up_1"] },
        { week: 13, ko: "내 머리 좀 만지지 마. (자꾸 만지면) 엉망이 될 거야. 아침에 20분이나 들여서 머리 예쁘게 만졌단 말이야.", en: "Stop touching my hair. You are gonna mess it up. I spent 20 minutes this morning getting it just right.", source: "Day 062 교재1", meaning: meanings["mess up_2"] },
        { week: 13, ko: "그가 취소하는 바람에 제 스케줄 전체가 꼬여 버렸습니다.", en: "His cancellation has messed up my whole schedule.", source: "Day 062 교재1", meaning: meanings["mess up_2"] },
        { week: 13, ko: "예상치 못한 일이 생겨 일상이 꼬이는 건 싫다.", en: "I don’t like when unexpected things mess up my routine.", source: "Day 062 교재1", meaning: meanings["mess up_2"] },
        { week: 13, ko: "Nick, 나 실수한 것 같아. 여자 친구에게 내 폰을 보여 주고 있는데, 다른 여자가 내게 메시지를 보냈어.", en: "Nick, I think I messed up. While I was letting my girlfriend look at my phone, another girl messaged me.", source: "Day 062 교재2", meaning: meanings["mess up_1"] },
        { week: 13, ko: "버너폰을 가지고 다녀야 한다고 내가 말했잖아!", en: "I told you to carry a burner phone!", source: "Day 062 교재2", meaning: null },
        { week: 13, ko: "생일이라고 해서 케이크를 만들어 주려 하다가, 베이킹파우더를 너무 많이 넣는 바람에 망쳤네요.", en: "I tried to make you a cake for your birthday, but I messed it up by putting in too much baking powder.", source: "Day 062 교재2", meaning: meanings["mess up_1"] },
        { week: 13, ko: "그래도 만들어 주려고 한 게 정말 고맙군요. 이 케이크 너무 “고마워서” 먹을 수가 없네요. 대신 아이스크림 먹으러 가요.", en: "How sweet of you for trying, though. I “appreciate” this cake too much to eat it. Let’s go get ice cream, instead.", source: "Day 062 교재2", meaning: null },
        { week: 13, ko: "아메리카노 사 왔어.", en: "I bought you an Americano.", source: "Day 062 교재2", meaning: null },
        { week: 13, ko: "아, 미안해. 나 커피 마시면 안 돼. 커피를 안 좋아하는 게 아니고, 카페인을 섭취하면 머리가 아프거든.", en: "Oh, I’m sorry. I can’t have any coffee. It’s not that I don’t like coffee. It’s just that caffeine messes me up.", source: "Day 062 교재2", meaning: meanings["mess up_2"] },
        { week: 13, ko: "나는 해외여행을 할 때 시차 때문에 힘든 일이 잘 없다.", en: "I normally don’t suffer from jet lag when I travel abroad.", source: "Day 062 교재3", meaning: null },
        { week: 13, ko: "이유는 잘 모르겠지만, 아마 다른 나라에 간다는 게 너무 설레서일지도 모르겠다.", en: "I’m not sure why, though; maybe because I’m always excited to be in a different country.", source: "Day 062 교재3", meaning: null },
        { week: 13, ko: "하지만 지난달 사장님으로부터 업무 회의차 토론토 출장을 가야 한다는 말을 들었고, 그날 밤 바로 출발해야 한다고 했다.", en: "However, last month I was told by my boss that I needed to fly to Toronto for a business conference, and that I would need to leave that night.", source: "Day 062 교재3", meaning: null },
        { week: 13, ko: "회의 준비는커녕 집에 가서 짐을 챙길 시간도 거의 없었다.", en: "I barely had time to go home and pack, let alone prepare for business meetings.", source: "Day 062 교재3", meaning: null },
        { week: 13, ko: "4일 동안 토론토에 있었고 회의는 잘 끝났지만, 출장에서 돌아온 후 계속 수면이 엉망인 상태가 이어지고 있다.", en: "I was there for four days and the meetings went fine, but my sleep has been messed up ever since I got back.", source: "Day 062 교재3", meaning: meanings["mess up_2"] },
        { week: 13, ko: "음악 좀 바꿔 줄래? 기분이 우울해지잖아.", en: "Can you change the music? It’s messing with my mood.", source: "Day 063 교재1", meaning: meanings["mess with_1"] },
        { week: 13, ko: "더 이상 Brandon이랑은 엮이기 싫어(안 놀아). 내 화를 돋워 싸움을 시작하게 하는 말만 한다니까.", en: "I don’t mess with Brandon anymore. He knows exactly what to say to rile me up and start a fight.", source: "Day 063 교재1", meaning: meanings["mess with_2"] },
        { week: 13, ko: "저는 출근할 때 더 이상 버스는 안 탑니다. 예측이 어렵고 (버스 타서) 지각한 적이 너무 많습니다.", en: "I don’t mess with the bus system anymore to get to work. It’s unpredictable and it made me late too many times.", source: "Day 063 교재1", meaning: meanings["mess with_2"] },
        { week: 13, ko: "그냥 한 말이야. 너무 예민하게 굴지 마.", en: "I was just messing with you. Don’t be so sensitive.", source: "Day 063 교재1", meaning: meanings["mess with_3"] },
        { week: 13, ko: "이봐, 내 카메라 설정 건드린 거야? 새로 찍은 사진이 죄다 과다 노출로 나오잖아.", en: "Hey, did you mess with the settings on my camera? All my new photos are overexposed.", source: "Day 063 교재1", meaning: meanings["mess with_4"] },
        { week: 13, ko: "늦은 시간에 커피 마시지 말아야겠어. 수면에 방해가 돼.", en: "I have to stop drinking coffee late; it messes with my sleep.", source: "Day 063 교재1", meaning: meanings["mess with_1"] },
        { week: 13, ko: "더 이상 술은 안 마십니다. 술 마셔서 좋을 게 하나도 없는 것 같아서요.", en: "I don’t mess with alcohol anymore. It just seems like nothing good ever comes out of drinking.", source: "Day 063 교재1", meaning: meanings["mess with_2"] },
        { week: 13, ko: "식중독 걸린 이후로는 여행 중에 길거리 음식은 안 먹습니다.", en: "Ever since I got food poisoning, I don’t mess with street food on my travels.", source: "Day 063 교재1", meaning: meanings["mess with_2"] },
        { week: 13, ko: "제 친구는 자기가 일본인인 양 메뉴판을 읽지 못하는 척하면서 식당 직원을 골탕 먹이는 버릇이 있습니다. 멍청한 녀석이죠.", en: "My friend likes to mess with servers by pretending he’s Japanese and can’t read the menu. He’s kind of a jerk.", source: "Day 063 교재1", meaning: meanings["mess with_3"] },
        { week: 13, ko: "내가 나가 있는 동안 누가 내 태블릿 건드린 거야? 내가 다운 받지도 않은 앱이 엄청 있네.", en: "Who messed with my new tablet while I was gone? There’s a bunch of apps that I didn’t download on it.", source: "Day 063 교재1", meaning: meanings["mess with_4"] },
        { week: 13, ko: "주방에 있는 분은 건드리면 안 된다는 걸 비싼 대가를 치르고 알게 되었어요. 다음 날 식중독으로 병원 신세를 지게 되었습니다.", en: "I learned the hard way not to mess with kitchen staff. I ended up in the hospital with food poisoning the next day.", source: "Day 063 교재1", meaning: meanings["mess with_5"] },
        { week: 13, ko: "다음 …시에 …하자, …알았지?", en: "Let’s… at… o’clock… next… okay?", source: "Day 063 교재2", meaning: null },
        { week: 13, ko: "뭐라고? 끊겨서 들려. 지하라서 신호가 끊기는 것 같아. 내려서 다시 전화할게.", en: "Sorry? You’re breaking up. I think being underground is messing with my signal. I’ll call you back when I get off.", source: "Day 063 교재2", meaning: meanings["mess with_1"] },
        { week: 13, ko: "내일 만우절이라 학생들 좀 골탕 먹이려고요.", en: "I am going to mess with my students tomorrow for April Fool’s Day.", source: "Day 063 교재2", meaning: meanings["mess with_3"] },
        { week: 13, ko: "진짜요? 어떤 계획인가요? 저도 같이 아이들 놀려 볼까 싶네요.", en: "Oh really? What do you have planned? Maybe I’ll get in on it with you.", source: "Day 063 교재2", meaning: null },
        { week: 13, ko: "Johnny가 뭐라고 했는지 들었어? 누가 걔 좀 혼내 줘야 해.", en: "Did you hear what Johnny said? Someone should teach him a lesson.", source: "Day 063 교재2", meaning: null },
        { week: 13, ko: "걔는 건들지 마. 이 동네에서 제일 센 녀석들이랑 친구니까.", en: "Don’t mess with him. He’s friends with some of the strongest guys in town.", source: "Day 063 교재2", meaning: meanings["mess with_5"] },
        { week: 13, ko: "안녕하세요, 여러분! 오 박사님이 오늘 함께 해 주셨습니다. 알코올 섭취와 과음의 기준에 대해 한 말씀해 주실 겁니다. 박사님, 시작하시죠.", en: "Hello, everyone! Dr. Oh is with us today to teach us a bit about alcohol consumption, and how much is too much. Doctor, please go ahead.", source: "Day 063 교재3", meaning: null },
        { week: 13, ko: "감사합니다. 아시다시피 많은 한국인이 퇴근 후 술 한잔하면서 긴장을 푸는 것을 좋아하지만, 문제는 말씀하신 것처럼, 어느 정도가 과한 것일까요?", en: "Thank you. As we all know, a lot of Koreans like to kick back with a few drinks after getting off work, but the question is, as you said, how much is too much?", source: "Day 063 교재3", meaning: null },
        { week: 13, ko: "사실 술은 조금만 마신다고 해도 너무 자주 마실 경우에는 건강에 해롭습니다.", en: "Actually, consuming even a little alcohol too frequently can have negative effects on our health.", source: "Day 063 교재3", meaning: null },
        { week: 13, ko: "우선 수면의 질을 떨어뜨립니다.", en: "First and foremost, alcohol really messes with your quality of sleep.", source: "Day 063 교재3", meaning: meanings["mess with_1"] },
        { week: 13, ko: "술을 먹어야겠다면 주 1회로 제한해야 하고, 적당히 마셔야 합니다.", en: "If you feel the need to indulge, you should limit yourself to drinking once a week, and in moderation.", source: "Day 063 교재3", meaning: null },
        { week: 13, ko: "오늘 밤에 나와. 파티 안 가면 후회할 거야.", en: "Hey, come out tonight. You don’t want to miss the party.", source: "Day 064 교재1", meaning: null },
        { week: 13, ko: "A: 아파서 지난 주말 콘서트에 못 갔다며. 맞아?", en: "A: I heard you were sick and couldn’t make it to the concert last weekend. Is that right?", source: "Day 064 교재1", meaning: null },
        { week: 13, ko: "B: 응. 정말 가고 싶었는데 전날 독감에 걸렸어.", en: "B: Yeah. I was really looking forward to it, but I got the flu the day before.", source: "Day 064 교재1", meaning: null },
        { week: 13, ko: "A: 정말 안됐다! 너무 좋은 기회를 놓쳤네! 정말 멋진 시간이었는데.", en: "A: Too bad! You really missed out! It was an amazing time.", source: "Day 064 교재1", meaning: meanings["miss out_1"] },
        { week: 13, ko: "지민 씨, 토요일 회의하기 전에 아팠다면서요. 걱정 마세요. (회의 때) 이렇다 할 특별한 내용은 없었어요.", en: "Hey Jimin, I heard you got sick before Saturday’s meeting. Don’t worry. You didn’t miss out on anything.", source: "Day 064 교재1", meaning: meanings["miss out_1"] },
        { week: 13, ko: "파티를 즐길 수 있는 기회 혹은 상사랑 술 마실 수 있는 기회를 놓치고 싶지 않거든.", en: "I don’t want to miss out on the party or on getting to drink with the boss.", source: "Day 064 교재1", meaning: meanings["miss out_1"] },
        { week: 13, ko: "A: 우리 가족들이 하와이에 가는데, 나는 일이 바쁘다고 했어.", en: "A: My family is going to Hawaii, but I told them I was too busy at work.", source: "Day 064 교재1", meaning: null },
        { week: 13, ko: "B: 뭐라고? 하와이 여행을 마다하는 게 말이 돼?", en: "B: What? Why would you want to miss out on a trip to Hawaii?", source: "Day 064 교재1", meaning: meanings["miss out_1"] },
        { week: 13, ko: "이건 너무 중요한 기회야! 절대로 그냥 보내지 않을 거야.", en: "This is a huge chance! I’m not going to miss out on it.", source: "Day 064 교재1", meaning: meanings["miss out_1"] },
        { week: 13, ko: "아파서 스키 여행 갈 수 있는 기회를 놓치다니. 너무 속상해!", en: "I can’t believe I missed out on the ski trip because I was sick. What a bummer!", source: "Day 064 교재1", meaning: meanings["miss out_1"] },
        { week: 13, ko: "도산대로에서 하는 Montana Choi의 파티에 꼭 와. 인맥을 쌓을 수 있는 기회를 놓치면 안 되니까.", en: "You have to come to Montana Choi’s party on Dosan Street. You don’t want to miss out on a chance to network.", source: "Day 064 교재2", meaning: meanings["miss out_1"] },
        { week: 13, ko: "알아. 나도 꼭 가서 그분과 친해지고 싶었어. 근데 내 스케줄을 확실히 모르겠어. 수요일까지 알려줘도 돼?", en: "I know. I was really hoping to go and get acquainted with him. I’m still not sure about my schedule, though. Can I let you know by Wednesday?", source: "Day 064 교재2", meaning: null },
        { week: 13, ko: "회식은 나랑 안 맞아. 상사가 소주를 강요하는 게 너무 싫거든.", en: "Team dinners aren’t really for me. I don’t like that supervisors insist on me drinking soju.", source: "Day 064 교재2", meaning: null },
        { week: 13, ko: "나도 마찬가지야. 나도 회사 회식 가는 거 싫어. 그래도 흥미로운 소소한 이야기를 놓치고 싶지 않아서 여전히 가긴 해.", en: "Same here. I don’t like going out to company dinners, either. But I still go because I don’t want to miss out on the juicy small talk.", source: "Day 064 교재2", meaning: meanings["miss out_1"] },
        { week: 13, ko: "못 오실 줄 알았더니 오셔서 다행입니다. (이번 행사를) 꼭 경험하시길 바랐거든요. 멋진 안경도 보시고 패션 쪽 사람들과도 어울릴 좋은 기회일 거예요.", en: "Well, I’m glad you could make it. I didn’t want you to miss out. It will be a good chance to check out these amazing glasses and mingle with people in the fashion industry.", source: "Day 064 교재2", meaning: meanings["miss out_1"] },
        { week: 13, ko: "팝업 행사 초대해 줘서 고맙습니다. 진짜 기대했습니다. 그나저나 안경테 추천해 주실 만한 것 있을까요?", en: "Thanks for inviting me to the pop-up event. I was really looking forward to it. Are there any particular frames you would recommend, by the way?", source: "Day 064 교재2", meaning: null },
        { week: 13, ko: "아무래도 SNS를 완전히 끊어야 할 것 같다. 특히 인스타그램을 말이다.", en: "I feel like I should quit social media altogether, especially Instagram.", source: "Day 064 교재3", meaning: null },
        { week: 13, ko: "친구들이 끊임없이 휴가를 보내거나 밤에 나가서 노는 걸 보면 다른 사람들은 인생을 충분히 즐기는데 나만 소외된 느낌이 든다.", en: "Seeing my friends constantly on holiday or enjoying nights out can make me feel like I am missing out while others are living their life to the fullest.", source: "Day 064 교재3", meaning: meanings["miss out_1"] },
        { week: 13, ko: "최근 우연히 보게 된 기사를 한번 보자.", en: "Take a look at this article I recently came across.", source: "Day 064 교재3", meaning: null },
        { week: 13, ko: "내용은 이렇다. “SNS는 사람들에게 비현실적인 기대를 갖게 하고, 자존감이 낮아지게 만든다. 인스타그램 때문에 여성들이 자신의 외모가 부족하다고 느끼게 된다.”", en: "It goes like this: “Social media posts can also set unrealistic expectations and create feelings of low self-esteem. Instagram easily makes girls and women feel as if their bodies aren’t good enough.”", source: "Day 064 교재3", meaning: null },
        { week: 13, ko: "여성으로서 이 기사에서 여자가 한 말에 너무 공감이 간다. 여러분은 어떤가?", en: "As a woman, I couldn’t agree more with what she said in the article. How do you feel?", source: "Day 064 교재3", meaning: null },
        { week: 13, ko: "A: Haley, 어젯밤 데이트는 어땠어?", en: "A: Haley, how was your date last night?", source: "Day 065 교재1", meaning: null },
        { week: 13, ko: "B: 너무 좋았어. 저녁 먹고, 조용한 와인바로 이동해서 몇 시간 동안 이야기를 나누었어. 이 남자가 내가 찾던 남자라는 생각이 들어.", en: "B: It was amazing. We had dinner and moved on to a quiet wine bar where we talked for hours. I really think this guy is the one.", source: "Day 065 교재1", meaning: meanings["move on_1"] },
        { week: 13, ko: "지하철에서 우연히 전 여자 친구를 마주쳤는데도 아무렇지도 않더군요. 그제서야 이제는 잊고 새출발해도 되겠구나 싶었습니다.", en: "I knew I was ready to move on when I ran into my ex on the subway and I felt completely normal around her.", source: "Day 065 교재1", meaning: meanings["move on_3"] },
        { week: 13, ko: "저는 하나의 업무를 완료하지 못하면 다음 일로 넘어가지 못하는 사람입니다. 멀티태스킹에 능한 사람이 아닙니다.", en: "I’m the kind of person who can’t move on until I completely finish a task. I’m not a multi-tasker.", source: "Day 065 교재1", meaning: meanings["move on_2"] },
        { week: 13, ko: "뉴욕에 3년 살았는데, 정말 좋은 경험이었습니다. 하지만 이젠 다른 도시에 가서 살 때가 된 것 같아요.", en: "I’ve lived in New York for three years and I’m really glad for the experience. But now, I think I am ready to move on.", source: "Day 065 교재1", meaning: meanings["move on_3"] },
        { week: 13, ko: "답을 모르겠으면, 다음 문제로 넘어갔다가 쉬운 것을 다 풀고 난 후에 다시 풀어 봐.", en: "When you don’t know the answer to a question, move on and try again when you’ve finished the easier ones.", source: "Day 065 교재1", meaning: meanings["move on_2"] },
        { week: 13, ko: "Sarah가 이번 주말에 소개팅하기로 했어. 전 남자 친구를 굉장히 빨리 잊는 것 같아.", en: "Sarah’s going on a blind date this weekend. I guess she moves on really fast.", source: "Day 065 교재1", meaning: meanings["move on_3"] },
        { week: 13, ko: "스캔들 이후에 그의 팬 중 많은 이들의 마음이 이미 떠난 상태다.", en: "Following the scandal, many of his fans have already moved on.", source: "Day 065 교재1", meaning: meanings["move on_4"] },
        { week: 13, ko: "이제 다음으로 넘어가도 될 것 같네요. 다음 슬라이드 띄우겠습니다.", en: "I think we’re ready to move on, so I’ll just pull up the next slide.", source: "Day 065 교재2", meaning: meanings["move on_2"] },
        { week: 13, ko: "잠시만요. 배터리 셀 부분을 좀 더 자세히 설명해 주실 수 있을까요? 그 부분이 조금 이해가 안 돼서요.", en: "Wait a second. Can you elaborate more on battery cells? You lost me a bit there.", source: "Day 065 교재2", meaning: null },
        { week: 13, ko: "어젯밤에 Jeff랑 Hailey를 데리고 나가서 저녁 식사했다면서? 어땠어? 오늘 아침에 보니 Jeff 몰골이 말이 아니던데.", en: "I heard you took Jeff and Hailey out to dinner last night. How did it go? Jeff was looking pretty rough this morning when I saw him.", source: "Day 065 교재2", meaning: null },
        { week: 13, ko: "응, 맞아. 1차로 삼겹살 먹고 2차는 공덕역에 있는 ‘언포게터블’이라는 바에 갔어. Jeff가 고주망태가 되어 여자들에게 추파를 던지기 전까지는 좋았는데 말이야. Hailey는 엄청 화가 났지.", en: "Yeah, I did. We first went out for pork belly before moving on to a bar named “Unforgettable” at Gongdeok station. We were having a good time until Jeff got totally wasted and started hitting on some women. Hailey was furious.", source: "Day 065 교재2", meaning: meanings["move on_1"] },
        { week: 13, ko: "아직 지원이에게 감정이 남아 있는 거니? 벌써 6개월이 지났잖아. 과거에 연연하지 말고 새출발해야지.", en: "Are you still upset about Jiwon? It’s been six months already. You can’t let the past get in the way. It’s time to move on.", source: "Day 065 교재2", meaning: meanings["move on_3"] },
        { week: 13, ko: "그게 말처럼 쉽지가 않아. 그녀를 잊을 수가 없어. 헤어진 건 너무 큰 실수였다는 생각 밖에 안 들어.", en: "I wish it was that easy. I can’t get over her. All I can think about is what a huge mistake I made.", source: "Day 065 교재2", meaning: null },
        { week: 13, ko: "예전에는 Lady Gaga의 엄청난 팬이었다. 하지만 최근 앨범은 그냥 쉽게 돈 벌려고 만든 느낌이다.", en: "I used to be a huge fan of Lady Gaga, but her latest album just feels like a cash grab.", source: "Day 065 교재3", meaning: null },
        { week: 13, ko: "이제 그녀의 전성기는 끝난 것 같다. 왜 많은 팬들이 마음이 떠나고 있는지 알겠다.", en: "It looks like her peak time in the spotlight is over, and I can see why many fans are moving on.", source: "Day 065 교재3", meaning: meanings["move on_4"] },
        { week: 13, ko: "그녀는 더 이상 음악계에서 의미 있는 역할을 하지 못하는 듯하다.", en: "She just doesn’t seem to play a real role in the music scene anymore.", source: "Day 065 교재3", meaning: null },
        { week: 13, ko: "팬들과도 너무 동떨어져 있는 것 같다. 특히 SNS에서의 적극적인 활동이 너무 부족하다.", en: "It seems like she’s lost touch with fans, especially with her lack of engagement on social media.", source: "Day 065 교재3", meaning: null },
        { week: 13, ko: "최근에는 예술적인 완성도를 유지하기보다는 돈 버는 데 더 집중하는 것 같아서, 정말 실망스럽다.", en: "Lately, it feels like she’s more focused on making money than maintaining her artistic integrity, which has really disappointed me.", source: "Day 065 교재3", meaning: null },

        // Week 14
        { week: 14, ko: "내 의상 어때? 진짜 경찰관처럼 보일까?", en: "What do you think of my costume? Could I pass for a real police officer?", source: "Day 066 교재1", meaning: meanings["pass for_1"] },
        { week: 14, ko: "네가 수염 기르면 아빠라고 해도 믿을 거야.", en: "If you grew a mustache, you could definitely pass for your dad.", source: "Day 066 교재1", meaning: meanings["pass for_1"] },
        { week: 14, ko: "제가 이 조선시대 가구의 복제품을 가지고 있는데, 대부분 사람들은 진짜 골동품이라고 해도 믿을 겁니다.", en: "I have this replica piece of Joseon Dynasty furniture. It could definitely pass for an authentic antique to most people.", source: "Day 066 교재1", meaning: meanings["pass for_1"] },
        { week: 14, ko: "그는 정상적인 은행원이자 남편인 척 거짓 삶을 살았다. 아무도 그가 사이코패스인 줄은 몰랐다.", en: "He was living his life, passing for a normal banker and husband. No one knew he was actually a psychopath.", source: "Day 066 교재1", meaning: meanings["pass for_2"] },
        { week: 14, ko: "민수는 영어를 너무 잘해서 재미 교포라고 해도 믿을 것이다.", en: "Minsu’s English is so good that he can pass for a Korean-American.", source: "Day 066 교재1", meaning: meanings["pass for_1"] },
        { week: 14, ko: "굉장히 아껴 쓴 시계라 새 제품이라고 해도 믿을 겁니다. 박스 개봉하고 거의 사용하지 않았거든요.", en: "This gently-used watch could pass for new. It’s barely been out of its box.", source: "Day 066 교재1", meaning: meanings["pass for_1"] },
        { week: 14, ko: "저는 파리에서 자랐습니다. 어떤 곳이건 여행 중에 새로운 장소에서 튀지 않고 묻어 가는 건 어려울 수 있지만, 파리 현지인처럼 보이고 싶거나 편안한 여행을 원한다면 알아 둬야 할 몇 가지가 있습니다. 로지 베이커리에서는 가장 신선한 바게트를 살 수 있습니다. 친구들과 나눠 먹을 수 있는 타르트도 살 수 있고, 출근 전에 간단하게 먹을 크루아상을 살 수도 있으며, 방과 후 간식을 먹을 수 있는 곳이기도 합니다.", en: "I grew up in Paris. It can be difficult to fit into any new place while traveling, but there are a few things I think you should know if you’re trying to pass for a Paris local or simply want to have a smooth trip. The Rouge Bakery is where you can get the freshest baguettes. It’s also a spot to buy tarts to share with friends, grab a quick croissant before work, and eat a snack after school.", source: "Day 066 교재1", meaning: meanings["pass for_2"] },
        { week: 14, ko: "너 영어를 너무 잘해서 원어민이라고 해도 믿겠어. 영미권 국가에는 한 번도 안 가 봤다고 하지 않았니? 그럼 영어를 어디에서 익힌 거야?", en: "Your English is so good that you could almost pass for a native speaker. Didn’t you mention that you’ve never been to any English-speaking countries? Where did you pick up your English, then?", source: "Day 066 교재2", meaning: meanings["pass for_1"] },
        { week: 14, ko: "그렇게 말해 줘서 고마워. 주로 미드 보면서 익혔어. 근데 서울에 영국인 친구들도 좀 있어서 이 친구들과 어울린 게 큰 도움이 되었어.", en: "Thank you for saying so. I mostly picked it up from watching American shows, but I’ve got some British friends in Seoul, and hanging out with them has really helped.", source: "Day 066 교재2", meaning: null },
        { week: 14, ko: "그분이 50대 후반이라는 것이 믿기지 않아. 틀림없이 피부관리를 정말 잘했을 거야. 서른이라고 해도 믿겠다.", en: "I can’t believe she is in her late 50s. She obviously has taken such good care of her skin. She could even pass for 30.", source: "Day 066 교재2", meaning: meanings["pass for_1"] },
        { week: 14, ko: "내 말이. 보니까 강남에 있는 고급 피부과에서 비싼 시술을 받는 듯해. 나도 그럴 형편이 되면 좋으련만.", en: "Totally. Apparently, she is getting some expensive treatments from a posh skin clinic in Gangnam. I wish I could afford that, too.", source: "Day 066 교재2", meaning: null },
        { week: 14, ko: "수상 소감에 대한 그녀의 통역 어떻게 봤어?", en: "What did you think of her interpretation of his acceptance speech?", source: "Day 066 교재2", meaning: null },
        { week: 14, ko: "정말 대단하더라. 전문 통역사라고 해도 믿을 거야.", en: "I was blown away. I think she could pass for a professional interpreter.", source: "Day 066 교재2", meaning: meanings["pass for_1"] },
        { week: 14, ko: "지난 크리스마스 때 나는 아이들을 위해 산타 역할을 하고 싶었다. 하지만 그때가 (이미) 12월 하순이라 저렴한 중고 의상밖에 구할 수가 없었다.", en: "Last Christmas, I wanted to play Santa for the kids, but it was late December, and all I could get my hands on was a cheap, used costume.", source: "Day 066 교재3", meaning: null },
        { week: 14, ko: "크리스마스쯤에 는 산타 복장을 찾는 사람이 많기 때문에 아무리 늦어도 12월 초까지는 주문해야 한다.", en: "Santa costumes are in high demand around Christmas, so you should really order one by early December at the latest.", source: "Day 066 교재3", meaning: null },
        { week: 14, ko: "내가 들어가자마자 아이들이 (내가) 변장한 걸 알아차리면 어쩌나 정말 걱정되었다.", en: "I was really worried that my kids would see through the disguise as soon as I walked in.", source: "Day 066 교재3", meaning: null },
        { week: 14, ko: "수염은 대걸레 같아 보였고, 옷에는 심지어 진짜 단추도 없었다.", en: "The beard looked like a mop, and the suit didn’t even have real buttons.", source: "Day 066 교재3", meaning: null },
        { week: 14, ko: "그래도 산타 옷을 입었고, 끝까지 (들키지 않기를 바라는) 희망을 잃지 않았다.", en: "Still, I put on the costume and hoped for the best.", source: "Day 066 교재3", meaning: null },
        { week: 14, ko: "거실에 들어갔더니 아이들의 눈이 기대감으로 반짝였다.", en: "When I came into the living room, the kids’ eyes lit up with excitement.", source: "Day 066 교재3", meaning: null },
        { week: 14, ko: "의상은 형편없었지만, 다행히 산타인 척 속일 수 있었고, 그날 저녁은 정말 신비로운 밤이었다.", en: "Despite the bad costume, I managed to pass for Santa, and the evening was a magical one.", source: "Day 066 교재3", meaning: meanings["pass for_2"] },
        { week: 14, ko: "내 꿈의 차인 포르쉐 911을 살 수 있는 기회를 그냥 포기할 수밖에 없었다.", en: "I had to pass up (on) getting my dream car, a Porsche 911.", source: "Day 067 교재1", meaning: meanings["pass up_1"] },
        { week: 14, ko: "허리선이 너무 타이트해서 너무 멋진 청바지를 아쉬워하며 그냥 포기해야만 했던 적이 있나요?", en: "Have you ever had to pass up (on) a pair of jeans that looked great, only because the waist was too tight?", source: "Day 067 교재1", meaning: meanings["pass up_1"] },
        { week: 14, ko: "A: 왜 세 병이나 산 거야? 한 병만 있으면 되는데.", en: "A: Why did you buy three bottles? We only needed one.", source: "Day 067 교재1", meaning: null },
        { week: 14, ko: "B: ‘투 플러스 원’ 행사를 하더라고. 그냥 지나칠 수가 없었어.", en: "B: It was buy two, get one free. I couldn’t pass that up.", source: "Day 067 교재1", meaning: meanings["pass up_1"] },
        { week: 14, ko: "다이어트 중이긴 한데, 사무실에서 공짜 도넛을 주면 절대 그냥 넘어갈 수는 없지.", en: "I’m on a diet, but I can never pass up (on) free donuts at the office.", source: "Day 067 교재1", meaning: meanings["pass up_1"] },
        { week: 14, ko: "새 옷이 필요하지는 않았지만 세일하는 걸 그냥 지나칠 수가 없었다.", en: "Even though I didn’t need a new dress, I couldn’t pass up (on) the sale.", source: "Day 067 교재1", meaning: meanings["pass up_1"] },
        { week: 14, ko: "제가 Olivia Palermo 스타일에 푹 빠져 있어서, 그녀를 직접 만날 수 있는 기회를 그냥 보낼 수는 없었습니다.", en: "I’ve been obsessed with Olivia Palermo’s style for a while, so I couldn’t pass up (on) the chance to meet her in person!", source: "Day 067 교재1", meaning: meanings["pass up_1"] },
        { week: 14, ko: "안녕하세요. 우연히 이 덴마크산 의자를 봤는데요. 제가 정말 구하고 싶었던 겁니다. 표기된 가격보다 더 지불할 용의가 있습니다.", en: "Hello. I just came across this Danish chair, and it’s something I was really hoping to get my hands on. I would be willing to pay even more than the listed price.", source: "Day 067 교재2", meaning: null },
        { week: 14, ko: "제안 감사합니다만, 안타깝게도 이미 다른 분에게 팔기로 해서 제안을 고사해야 할 것 같습니다.", en: "Thank you for your offer, but unfortunately, I’ll have to pass it up because I already promised to sell the chair to someone else.", source: "Day 067 교재2", meaning: meanings["pass up_1"] },
        { week: 14, ko: "우와, 저 줄 좀 봐. 가서 무슨 일인지 한번 보자. (알고 보니 커피를 공짜로 나눠 주고 있었다.) 내가 공짜 커피는 절대로 그냥 지나치지 않지!", en: "Wow, check out that line. Let’s go over and check out what’s going on. (It turned out they were handing out free coffee.) I never pass up on free drinks!", source: "Day 067 교재2", meaning: meanings["pass up_1"] },
        { week: 14, ko: "친구야, 그냥 넘어가는 게 어때? 한국 속담에 이런 말이 있어. “공짜 좋아하면 대머리 된다.”", en: "Hey, dude, can’t we skip it? There is this saying in Korea. “If you go after only free things, you’ll lose your hair.”", source: "Day 067 교재2", meaning: null },
        { week: 14, ko: "너 이미 가죽 재킷 많잖아. 그냥 있는 걸로 버티지 그래?", en: "You already have enough leather jackets. Why don’t you just make do with what you already have?", source: "Day 067 교재2", meaning: null },
        { week: 14, ko: "응, 이미 많지. 근데 이 천연 가죽 재킷이 50만 원에 세일하는 걸 보니까 그냥 못 지나치겠더라고.", en: "Yeah, I know I already have enough, but when I saw this genuine leather jacket on sale for 500,000 won, I couldn’t pass it up.", source: "Day 067 교재2", meaning: meanings["pass up_1"] },
        { week: 14, ko: "29만 킬로미터를 탄 2006년산 시에나 구매에 대한 조언이 필요합니다", en: "Need advice on buying a 2006 Sienna with 290,000 km", source: "Day 067 교재3", meaning: null },
        { week: 14, ko: "안녕하세요. 이곳은 처음입니다. 포스팅을 해도 될지는 잘 모르겠지만, 저는 믿을만한 밴을 알아보고 있는 중년 여성입니다. 차 관리에 대해서는 잘 모르고요.", en: "Hi, I’m new here. I don’t know if this is OK to post, but I’m an older woman who is trying to find a dependable van, and I don’t know much about car maintenance.", source: "Day 067 교재3", meaning: null },
        { week: 14, ko: "내일 차를 보러 가기로 예약해 두었습니다. 이 차는 주행거리가 29만 킬로미터 정도 된 차입니다.", en: "I have an appointment to look at a car tomorrow with about 290,000 km on it.", source: "Day 067 교재3", meaning: null },
        { week: 14, ko: "관리를 잘 한 것 같고 상태도 좋아 보입니다.", en: "It seems well-maintained, and looks fine.", source: "Day 067 교재3", meaning: null },
        { week: 14, ko: "정비사가 차 상태를 확인할 예정이지만, 제가 보기에는 타이밍 벨트를 교체할 시점이 된 것 같습니다.", en: "I’m having a mechanic check it out, but from what I can tell, the timing belt probably needs replacing about now, right?", source: "Day 067 교재3", meaning: null },
        { week: 14, ko: "차주는 제가 차를 보기도 전에 가격을 530만 원에서 340만 원으로 깎아 주었습니다.", en: "The owner gave me a discount on the price from 5.3 million won to 3.4 million won before I even took a look at it.", source: "Day 067 교재3", meaning: null },
        { week: 14, ko: "이 차가 내년에 수리비로 수백만 원이 들어가는 건 아닌지 궁금합니다.", en: "I just wanted to know if it’s going to end up costing me millions in maintenance over the next year.", source: "Day 067 교재3", meaning: null },
        { week: 14, ko: "그럴 경우 (아쉽지만) 이번 기회를 그냥 보내야 할 것 같고요. 그래도 좋은 밴인 것 같기는 합니다.", en: "If so, I will have to pass it up, even though it looks like a nice van.", source: "Day 067 교재3", meaning: meanings["pass up_1"] },
        { week: 14, ko: "결국 제가 계산을 해 버렸어요.", en: "I ended up picking up the tab.", source: "Day 068 교재1", meaning: null },
        { week: 14, ko: "뭐 좀 사다 줄까?", en: "Do you want me to pick anything up for you?", source: "Day 068 교재1", meaning: meanings["pick up_3"] },
        { week: 14, ko: "집에 가는 길에 저녁거리 좀 사 갈게.", en: "I’ll pick up something for dinner on my way home.", source: "Day 068 교재1", meaning: meanings["pick up_3"] },
        { week: 14, ko: "몽골 여행 중에 우연찮게 한국에는 없는 산자나무 열매 잼을 사게 됐다.", en: "On our trip to Mongolia, we picked up sea buckthorn jam, which isn’t available back home.", source: "Day 068 교재1", meaning: meanings["pick up_3"] },
        { week: 14, ko: "원두는 쏟으면 줍기가 (너무) 번거롭다. 튀어서 여기저기 가 버린다.", en: "Coffee beans are a hassle to pick up if you spill them. They bounce and end up going everywhere.", source: "Day 068 교재1", meaning: meanings["pick up_1"] },
        { week: 14, ko: "내가 회사로 태우러 갈게.", en: "I will pick you up from work.", source: "Day 068 교재1", meaning: meanings["pick up_2"] },
        { week: 14, ko: "CU에서 커피 살 건데, 너도 필요하니?", en: "I’ll pick up some coffee at the CU. Would you like some?", source: "Day 068 교재1", meaning: meanings["pick up_3"] },
        { week: 14, ko: "A: ‘킬로미터’를 ‘clicks’로 표현하는 분은 당신이 처음이네요.", en: "A: You’re the first person I’ve heard use the word “clicks” for “kilometers.”", source: "Day 068 교재1", meaning: null },
        { week: 14, ko: "B: 네, 회사에 캐나다 분들이 있는데 그분들 때문에 그렇게 표현하게 된 것 같아요.", en: "B: Yeah, I think I picked up that expression from the Canadians in my office.", source: "Day 068 교재1", meaning: meanings["pick up_4"] },
        { week: 14, ko: "여러분, 어제 마친 부분부터 다시 이야기할까요?", en: "OK, guys, let’s pick up where we left off yesterday.", source: "Day 068 교재1", meaning: meanings["pick up_5"] },
        { week: 14, ko: "그거 고수야? 으으… 내가 고수 별로 안 좋아한다고 말하지 않았나? 그나저나 어디서 산 거야? 신선한 고수를 찾기 힘들거든.", en: "Is that cilantro? Ugh… didn’t I mention that I don’t really care for cilantro? Where did you pick that up, by the way? It’s kind of hard to find fresh cilantro.", source: "Day 068 교재2", meaning: meanings["pick up_3"] },
        { week: 14, ko: "앗, 완전 깜박했다. 숙대입구역 바로 옆에 채소 가게가 있어.", en: "Oh, dang it. That totally slipped my mind. There is this produce store right next to Sookmyung Women’s University station.", source: "Day 068 교재2", meaning: null },
        { week: 14, ko: "맛있는 올리브 치즈 빵 사 왔어. 먹어 볼래? 대전에 출장 갈 때마다 성심당에서 빵을 사거든.", en: "I got you this delicious olive cheese bread. Wanna try some? Whenever I go to Daejeon for business, I always pick up some bread from Sungsimdang.", source: "Day 068 교재2", meaning: meanings["pick up_3"] },
        { week: 14, ko: "고맙지만 괜찮아. 빵 먹으면 속이 더부룩해서. 빵은 뭔가 내 몸에 안 맞아.", en: "I’m good, thanks. I feel bloated when I have bread. There must be something about bread that just doesn’t agree with me.", source: "Day 068 교재2", meaning: null },
        { week: 14, ko: "야간 근무하면서 야식하는 나쁜 습관이 생긴 것 같아.", en: "It seems like I’ve picked up a bad habit of late-night snacking from working the night shift.", source: "Day 068 교재2", meaning: meanings["pick up_4"] },
        { week: 14, ko: "아! 그래서 지난 몇 주 동안 살이 찐 거구나. 근데 야식은 정말 몸에 안 좋아. 꼭 줄여야 해.", en: "Aha! That explains the extra pounds you’ve put on in the last few weeks. That’s totally unhealthy. You should definitely cut down.", source: "Day 068 교재2", meaning: null },
        { week: 14, ko: "여보, 숙모님이 우리 아파트 잘 찾아오실지 조금 걱정이네. 이번이 서울 첫 방문이잖아.", en: "Honey, I am a bit worried that your aunt won’t be able to find her way to our apartment. This is her first visit to Seoul, after all.", source: "Day 068 교재3", meaning: null },
        { week: 14, ko: "걱정 마. 내가 공항에 마중 나갈 거야. 그러면 숙모님이 지하철 타느라 헤매지 않으셔도 되니까.", en: "No worries. I’ll pick her up at the airport. That way, she doesn’t have to try and figure out the subway system.", source: "Day 068 교재3", meaning: meanings["pick up_2"] },
        { week: 14, ko: "그럼 너무 좋지. 그런데 오늘 밤에 줌 회의 있다고 그러지 않았어?", en: "That would be so nice. But didn’t you mention that you have a Zoom meeting tonight?", source: "Day 068 교재3", meaning: null },
        { week: 14, ko: "다행히 다음 주 월요일로 미뤄졌어.", en: "That has been pushed back to next Monday, thankfully.", source: "Day 068 교재3", meaning: null },
        { week: 14, ko: "너무 잘됐다! 그럼 당신이 (마중) 나간 동안 나는 마트에 들러서 장을 좀 볼게.", en: "Well, that turned out perfectly! I am going to swing by the store to pick up some groceries while you are out, then.", source: "Day 068 교재3", meaning: meanings["pick up_3"] },
        { week: 14, ko: "좋아! 우리가 집에 도착하면 9시쯤 될 것 같아.", en: "Sounds like a plan! I think it’ll be around 9 o’clock when we get home.", source: "Day 068 교재3", meaning: null },
        { week: 14, ko: "그녀는 정말 눈치가 없어.", en: "She seems terrible at taking hints.", source: "Day 069 교재1", meaning: null },
        { week: 14, ko: "금방 알아차리셨네요(= 눈치가 빠르시네요).", en: "You figured it out right away.", source: "Day 069 교재1", meaning: null },
        { week: 14, ko: "지금은 James를 귀찮게 안 할래. 아침에 James가 굉장히 예민했던 거 눈치 못 챘니?", en: "I wouldn’t bother James right now. Didn’t you pick up on how irritable he was this morning?", source: "Day 069 교재1", meaning: meanings["pick up on_1"] },
        { week: 14, ko: "제 남편은 제가 아무리 눈치를 줘도 못 알아차립니다.", en: "My husband never picks up on any of my hints.", source: "Day 069 교재1", meaning: meanings["pick up on_1"] },
        { week: 14, ko: "A: 밤새 뒤척였어. 한 숨도 못 잤어. (다음 날) 바쁜 날 직전이면 꼭 이래.", en: "A: I was tossing and turning all night. I couldn’t sleep at all. That always happens right before a busy day.", source: "Day 069 교재1", meaning: null },
        { week: 14, ko: "B: 정말? 난 전혀 몰랐네. 저녁 식사 자리에서 힘이 넘치고 사람들과도 잘 어울리고 해서 말이야.", en: "B: Really? I didn’t pick up on that at all. You seemed energetic and were mingling with everyone at dinner tonight.", source: "Day 069 교재1", meaning: meanings["pick up on_1"] },
        { week: 14, ko: "민지는 생각보다 빠르게 언어의 뉘앙스를 알아차리더군요. 타고났어요!", en: "Minji picked up on the nuances of the language faster than expected. She’s a natural!", source: "Day 069 교재1", meaning: meanings["pick up on_1"] },
        { week: 14, ko: "A: 다섯 살짜리 아들이 학교에서 욕을 하는 바람에 문제가 생겼어. 나한테 배운 게 확실해.", en: "A: My 5-year-old son got in trouble for swearing in school. He must’ve learned that from me.", source: "Day 069 교재1", meaning: null },
        { week: 14, ko: "B: 아들 있는 데서는 말 조심해야 해. 애들은 듣는 건 전부 흡수한단 말이야.", en: "B: Be careful what you say around him. Kids pick up on everything they hear.", source: "Day 069 교재1", meaning: meanings["pick up on_1"] },
        { week: 14, ko: "그 둘 대화가 없는 것 눈치챘어? 헤어졌나 봐….", en: "Did you pick up on the lack of conversation between those two? It seems like they broke up…", source: "Day 069 교재2", meaning: meanings["pick up on_1"] },
        { week: 14, ko: "정말 그렇게 생각해? 네가 그 말을 하니까 지난번에 Sarah랑 외출했을 때 커플 반지를 안 끼고 있었네. 야, 너 정말 이런 것에 눈치 빠르구나. 네가 말 안 했으면 난 전혀 몰랐을 거야.", en: "Do you really think so? Now that you mention it, I noticed Sarah wasn’t wearing her couple ring the last time we went out. Hey, you’re really good at picking up on stuff like that. I would have never guessed unless you said something.", source: "Day 069 교재2", meaning: meanings["pick up on_1"] },
        { week: 14, ko: "Nicholas가 오늘 아침에 기분이 안 좋아 보이더라. 어젯밤에 무슨 일 있었나 싶기도 하네.", en: "Nicholas seemed to be in a bad mood this morning. I wonder if something happened last night.", source: "Day 069 교재2", meaning: null },
        { week: 14, ko: "진짜 그랬어? 난 모르겠던데. 한번 물어보지 그래?", en: "Did he really? I didn’t pick up on that. Why don’t we ask him?", source: "Day 069 교재2", meaning: meanings["pick up on_1"] },
        { week: 14, ko: "그 술집 분위기 이상한 거 느꼈니?", en: "Did you pick up on the strange vibe in that pub?", source: "Day 069 교재2", meaning: meanings["pick up on_1"] },
        { week: 14, ko: "그래! 아마 여자라고는 우리밖에 없어서 그런 걸 거야. 여자들은 잘 안 가는 곳이었던 것 같아. 내가 있을 곳이 아닌 느낌이었어.", en: "Yes! I think it was because we were the only girls there. I guess it was the kind of place that girls don’t usually go to. I felt like I didn’t belong there.", source: "Day 069 교재2", meaning: null },
        { week: 14, ko: "제게 (영어로의) 전화 통화가 어렵다고 호소하는 한국인 학생들이 있습니다.", en: "I’ve got some Korean students who complain to me about the difficulties of talking on the phone.", source: "Day 069 교재3", meaning: null },
        { week: 14, ko: "그들은 이렇게 말합니다. “영어로 전화 통화를 할 때면 상대방 말을 이해하기 어렵습니다.”", en: "They say, “I can barely understand what the other person is saying when we speak in English.”", source: "Day 069 교재3", meaning: null },
        { week: 14, ko: "이들이 왜 그런 말을 하는지 알겠어요.", en: "You know, I see where they’re coming from.", source: "Day 069 교재3", meaning: null },
        { week: 14, ko: "소통이라는 것이 그저 말로 하는 표현만은 아니니까요.", en: "Communication itself isn’t just about verbal expressions.", source: "Day 069 교재3", meaning: null },
        { week: 14, ko: "몸짓 언어와 표정도 중요한 부분입니다.", en: "Our body language and expressions are also a huge part.", source: "Day 069 교재3", meaning: null },
        { week: 14, ko: "그래서 저는 줌 수업 시 항상 학생들에게 카메라를 켜라고 합니다.", en: "So I always encourage my students to turn on their cameras during Zoom classes.", source: "Day 069 교재3", meaning: null },
        { week: 14, ko: "서로의 얼굴을 볼 수 있으면 수업 내용을 파악하기가 훨씬 더 쉬워집니다.", en: "It’s so much easier for them to pick up on what’s being communicated if we can see each other’s faces.", source: "Day 069 교재3", meaning: meanings["pick up on_1"] },
        { week: 14, ko: "반창고 떼는 건 진짜 아프다. 그래서 빨리 확 떼어 버린다.", en: "Pulling off bandages can be really painful, so I choose to rip them off quickly.", source: "Day 070 교재1", meaning: meanings["pull off_1"] },
        { week: 14, ko: "저녁을 거하게 먹고 나면 청바지 벗는 게 쉽지 않다.", en: "I have a hard time pulling my jeans off after a big dinner.", source: "Day 070 교재1", meaning: meanings["pull off_1"] },
        { week: 14, ko: "다른 사람들은 벙거지 모자를 쓰면 멋진 것 같은데, 나는 (벙거지 스타일을) 소화하기 어렵다.", en: "I think other people look cool in bucket hats, but I can’t pull it off.", source: "Day 070 교재1", meaning: meanings["pull off_2"] },
        { week: 14, ko: "A: 마감시간 맞추려면 24시간 이내에 책을 50페이지나 써야 해.", en: "A: I have 24 hours to write 50 pages before my book deadline.", source: "Day 070 교재1", meaning: null },
        { week: 14, ko: "B: 이런. 할 수 있겠어?", en: "B: Oh my. Do you think you can pull it off?", source: "Day 070 교재1", meaning: meanings["pull off_3"] },
        { week: 14, ko: "(저는) 아침에 엘리베이터에 탈 때 거울로 매무새를 확인하고 셔츠에 붙은 보푸라기나 고양이 털을 떼 냅니다.", en: "When I’m taking the elevator in the morning, I check myself out in the mirror and pull off any lint or cat hair on my shirt.", source: "Day 070 교재1", meaning: meanings["pull off_1"] },
        { week: 14, ko: "20대가 지나면 소화하기 어려운 20가지 스타일", en: "20 Looks That Are Really Hard to Pull Off Past Your Twenties", source: "Day 070 교재1", meaning: meanings["pull off_2"] },
        { week: 14, ko: "주연 배우가 아팠는데도 개막일 밤에 믿기 힘든 연기를 보여 주었다.", en: "The lead actor was sick, but he still pulled off an incredible performance on opening night.", source: "Day 070 교재1", meaning: meanings["pull off_3"] },
        { week: 14, ko: "아침에 등산을 다녀왔더니 발이 부은 것 같아. 신발이 안 벗겨져.", en: "I think my feet are swollen from this morning’s hike. It’s really hard to pull off my shoes.", source: "Day 070 교재2", meaning: meanings["pull off_1"] },
        { week: 14, ko: "응, 나도 등산 오래 하면 그럴 때가 있어. 도와줄까? 그나저나 등산은 어디로 갔던 거야?", en: "Yeah, that sometimes happens to me after a long hike. Do you need a hand? Where did you go hiking, by the way?", source: "Day 070 교재2", meaning: null },
        { week: 14, ko: "이 엄청난 틱톡 영상 좀 봐! 이 학생이 어떻게 이런 걸 할 수 있는지 믿기지 않아. 춤추는 모습이 거의 바닥 위를 떠다니네.", en: "Look at this amazing TikTok video! I can’t believe this student can even pull off something like this. The way he’s dancing, he’s basically floating over the floor.", source: "Day 070 교재2", meaning: meanings["pull off_3"] },
        { week: 14, ko: "응. 나 그 영상 봤어. 2억 뷰를 기록했고, ‘좋아요’도 230만 개가 달렸나 보더라.", en: "Oh, yeah. I’ve seen that video. Apparently, it’s gotten over 200 million views and 2.3 million likes on TikTok.", source: "Day 070 교재2", meaning: null },
        { week: 14, ko: "머리를 파란색 염색할까 고민 중인데, 내가 소화할 수 있을지 모르겠네. 나한테 어울릴까?", en: "I’ve been thinking about dyeing my hair blue, but I’m not sure I can pull it off. Do you think it would suit me?", source: "Day 070 교재2", meaning: meanings["pull off_2"] },
        { week: 14, ko: "무슨 생각을 하는 거야? 너 60대잖아. 네 나이 때 그런 말도 안 되는 색깔을 소화할 수 있는 사람은 없어.", en: "What are you thinking? You’re in your 60s. Nobody your age could pull off something that crazy.", source: "Day 070 교재2", meaning: meanings["pull off_2"] },
        { week: 14, ko: "나는 손흥민 선수가 뛰는 토트넘의 골수 팬이다.", en: "I am a big fan of Tottenham, the team that Son Heung-min plays for.", source: "Day 070 교재3", meaning: null },
        { week: 14, ko: "지난 주말에는 첼시와의 경기가 있었다.", en: "They had a match against Chelsea last weekend.", source: "Day 070 교재3", meaning: null },
        { week: 14, ko: "전반에 2점 차이로 지고 있었지만, 후반에 손흥민 선수가 해트 트릭을 성공했다.", en: "In the first half they were down by two goals, but Son pulled off a hat trick in the second half.", source: "Day 070 교재3", meaning: meanings["pull off_3"] },
        { week: 14, ko: "후반 75분까지 지고 있었는데 승리를 따냈다니 믿기지 않았다.", en: "It was unbelievable that they managed to pull off a victory when they were losing the game well into 75 minutes.", source: "Day 070 교재3", meaning: meanings["pull off_3"] },
        { week: 14, ko: "나는 현재 (해외) 온라인 MBA 과정을 이수 중이다.", en: "I am currently working on an online MBA.", source: "Day 070 교재3", meaning: null },
        { week: 14, ko: "원래는 리포트를 마쳐서 영국 시각으로 자정까지 제출해야만 했다.", en: "I was actually already supposed to have finished my paper and turned it in by midnight, British time.", source: "Day 070 교재3", meaning: null },
        { week: 14, ko: "근데 시차 때문에 2시간밖에 남지 않았다는 걸 몰랐다. 그래서 제때 제출하지 못했다.", en: "But with the time difference, I didn’t realize that I had only two hours left, and I couldn’t quite pull it off in time.", source: "Day 070 교재3", meaning: meanings["pull off_3"] },
        { week: 14, ko: "다행히 교수님께 말씀드렸더니 기한을 연장해 주셔서 벌칙 없이 리포트를 제출할 수 있었다.", en: "Thankfully, after I talked to my professor, he extended the deadline so I could submit the paper without penalty.", source: "Day 070 교재3", meaning: null },
        { week: 14, ko: "운이 좋았다. 하지만 앞으로는 같은 실수를 하지 않도록 조심해야 할 것 같다.", en: "I was lucky, but I’ll have to be careful not to make the same mistake in the future.", source: "Day 070 교재3", meaning: null }
    ];

    // 3. 영어회화 데이터 (Week 13~14)
    const rawConvData = [
        // Week 13
        { week: 13, source: "Day061 교재1", ko: "미안한데 잘 못 들었어요. 한 번만 더 이야기해 주시겠어요?", en: "Oh, I’m sorry. I didn’t catch that. Could you repeat it?" },
        { week: 13, source: "Day061 교재1", ko: "성함을 못 들은 것 같습니다.", en: "I’m afraid I didn’t catch your name." },
        { week: 13, source: "Day061 교재1", ko: "(이사한다는 말을 듣고) 날짜를 잘 못 들었어. 언제 다시 이사 간다고?", en: "I didn’t catch the date. When are you moving out again?" },
        { week: 13, source: "Day061 교재1", ko: "(발표자가 청중에게) 혹시 놓친 부분이 있을까요?", en: "Is there anything you weren’t able to catch?" },
        { week: 13, source: "Day061 교재1", ko: "예산에 관해 이야기하실 때 제가 발표 내용 일부를 놓쳤어요.", en: "I didn’t catch the part of your presentation when you talked about the budget." },
        { week: 13, source: "Day061 교재2", ko: "안녕하세요, 38 사이즈로 새 신발 있는지 문의드려요.", en: "Hello, I was wondering if you have the new shoes in size 38." },
        { week: 13, source: "Day061 교재2", ko: "죄송한데, 무슨 사이즈라고요? 잘 못 들었어요.", en: "I’m sorry? What size? I didn’t catch that." },
        { week: 13, source: "Day061 교재2", ko: "두 번째 책 제목이 뭐라고 했나요? 저희 집 고양이가 뭘 넘어뜨리는 바람에 못 들었어요.", en: "What did you say was the title of your second book? I didn’t catch that because my cat knocked something over." },
        { week: 13, source: "Day061 교재2", ko: "하하, 괜찮아요. 제 책에 관심 가져 주시는 것만으로도 좋은데요.", en: "Haha, no problem. I’m just glad you’re interested in my work." },
        { week: 13, source: "Day061 교재2", ko: "죄송한데, Kline 선생님? 3, 4번 문제 답을 못 들었어요.", en: "Excuse me, Mr. Kline? I didn’t catch the answers to numbers 3 and 4." },
        { week: 13, source: "Day061 교재2", ko: "아, 그래. 다시 불러 줄게.", en: "Ah, okay. I’ll give the answers again." },
        { week: 13, source: "Day061 교재3", ko: "(줌 회의 진행자가 참석자들에게)\n죄송한데 하시는 말씀이 잘 안 들립니다. 다들 회의 참여 전에 마이크가 되는지 꼭 확인 부탁드립니다. 다시 한번 말씀드리지만 뭘 드시거나 마시면 안 됩니다. 주의가 산만해질 수 있으니까요. 마지막으로, 반려동물이나 아이들은 다른 방에 두시는 것도 잊지 마세요.", en: "I’m sorry. I can’t catch what you’re saying. Everyone, please make sure that your mics are working before entering the meeting. As a reminder, you’re not supposed to eat or drink anything. That can be quite distracting. Finally, please make sure to keep your pets and children in another room." },
        { week: 13, source: "Day061 교재4", ko: "다시 한번 말씀해 주시겠어요? 소음 때문에 잘 못 들었어요.", en: "Could you say that again? I couldn’t quite make you out over all the noise." },
        { week: 13, source: "Day061 교재4", ko: "대충 들리는 말로는, 우리 기차가 10분 정도 늦게 대전역에 도착한다고 하네.", en: "From what I could make out, our train will get to Daejeon station maybe 10 minutes late." },
        { week: 13, source: "Day061 교재4", ko: "동양인들에게는 (미국식과는 다른) 영국식 억양이 알아듣기 힘들 수 있어요.", en: "For Asians, the different British accents can be hard to make out." },
        { week: 13, source: "Day061 대표", ko: "죄송해요. 못 들었어요.", en: "I’m sorry. I didn’t catch that." },
        { week: 13, source: "Day062 교재1", ko: "당신 어제 새벽 3시나 되어서 집에 들어온 데다, 술 냄새가 진동하더군. 오늘 아픈 게 당연한 거야.", en: "You didn’t get home until 3 a.m., and you reeked of alcohol. No wonder you feel sick today." },
        { week: 13, source: "Day062 교재1", ko: "너희 동네에서 시위가 있었다고 뉴스에서 들었어. 그래서 늦었구나.", en: "I heard on the news that there was a protest in your neighborhood. No wonder you’re late." },
        { week: 13, source: "Day062 교재1", ko: "그 사람은 패션 감각이 전혀 없어요. 그러니까 여자 친구가 안 생기죠.", en: "He has zero fashion sense. No wonder he can’t find a girlfriend." },
        { week: 13, source: "Day062 교재1", ko: "공급망 문제가 있으니, 가격이 올라가는 건 당연하죠.", en: "There’s a supply chain issue, so no wonder prices are rising." },
        { week: 13, source: "Day062 교재1", ko: "재료가 기본적으로 버터, 밀가루, 설탕이군. 그래서 맛이 좋은 거구나.", en: "The ingredients are basically just butter, flour, and sugar. No wonder it tastes good." },
        { week: 13, source: "Day062 교재2", ko: "Gerry가 어젯밤에 사장이랑 소주 다섯 병 마셨다더라.", en: "I heard Gerry drank five bottles of soju with the boss last night." },
        { week: 13, source: "Day062 교재2", ko: "아, 그래서 아침에 그 친구 눈이 그렇게 빨갰구나.", en: "Oh, no wonder his eyes were so red this morning." },
        { week: 13, source: "Day062 교재2", ko: "간식 고마워요. 아침 먹고는 아무것도 못 먹었어요.", en: "Thank you for the snack. I didn’t have anything since breakfast." },
        { week: 13, source: "Day062 교재2", ko: "알죠! 그러면 당연히 배고프죠.", en: "I see! No wonder you were so hungry." },
        { week: 13, source: "Day062 교재2", ko: "들어 보니까 은행 직원들은 거의 밤 9시까지 야근을 해야 한대.", en: "I heard some bank workers pretty much have to stick around the office until 9 p.m." },
        { week: 13, source: "Day062 교재2", ko: "그래서 파업을 하는 거구나. 돈을 그렇게 많이 받는데 왜 파업을 하나 했거든.", en: "No wonder they’re on strike. I was wondering, since they get paid so much." },
        { week: 13, source: "Day062 교재3", ko: "타임스퀘어 근처 식당에서 산 이 햄버거 크기 좀 봐. 메뉴에서 봤을 때는 이렇게 큰 줄 몰랐어. 게다가 브레드 스틱도 같이 나오네. 이러니 미국 사람들이 과체중인 게 당연하지.", en: "Look at the size of this hamburger I got from a diner near Times Square. When I saw it on the menu, it didn’t look this big! And it comes with a side of breadsticks. No wonder Americans tend to be overweight." },
        { week: 13, source: "Day062 교재4", ko: "아침으로 시리얼을 먹은 거야? 좀 더 든든한 걸로 먹어야지.", en: "You just had cereal for breakfast? You should have something more substantial than that." },
        { week: 13, source: "Day062 교재4", ko: "아침을 거르는 경우가 대부분입니다.", en: "I skip breakfast, more often than not." },
        { week: 13, source: "Day062 교재4", ko: "오늘 나랑 점심 가볍게 할까?", en: "You wanna grab lunch with me today?" },
        { week: 13, source: "Day062 대표", ko: "어쩐지 기분이 상쾌해 보이더라.", en: "No wonder you look so refreshed." },
        { week: 13, source: "Day063 교재1", ko: "제 상황에 해당하는 딱 맞는 단어가 생각이 안 납니다.", en: "I can’t think of the right word for my situation." },
        { week: 13, source: "Day063 교재1", ko: "‘화가 나’보다 내 감정을 더 잘 표현할 수 있는 단어는 없는 듯해.", en: "I can’t think of a better word to describe how I feel than ‘angry’." },
        { week: 13, source: "Day063 교재1", ko: "전시회 너무 멋졌어. 오후 시간을 이보다 더 잘 보낼 수가 있을까?", en: "What a nice exhibition! I can’t think of a better way to spend my afternoon off." },
        { week: 13, source: "Day063 교재1", ko: "남은 치즈를 어디에다 써야 할지 모르겠네.", en: "I can’t think of a use for all this leftover cheese." },
        { week: 13, source: "Day063 교재1", ko: "듀얼 모니터 쓰면 너무 편리해. 동시에 여러 가지 작업을 하거나 작업을 바꿔 가며 하는 게 가능하거든. 단점은 찾을 수가 없어.", en: "Using dual monitors is really convenient. I can multitask or switch between tasks. I can’t think of any downside." },
        { week: 13, source: "Day063 교재2", ko: "아는 사람 중에 전기차 타는 사람 있어?", en: "Do you know anyone who has an electric vehicle?" },
        { week: 13, source: "Day063 교재2", ko: "당장은 생각나는 사람이 없는데 그래도 한 명은 있을 거야. 자동차 회사랑 딜러들 모두 전기차 홍보에 힘쓰고 있잖아.", en: "I can’t think of anyone at the moment, but I must know at least one. Car makers and dealers are all trying to promote electric vehicles." },
        { week: 13, source: "Day063 교재2", ko: "선생님, 한국어 ‘정’에 해당하는 좋은 번역은 뭘까요?", en: "Sir, what would be a good translation for the Korean term, ‘Jeong’?" },
        { week: 13, source: "Day063 교재2", ko: "네, 그 질문 진짜 많이 받았는데요. 저도 딱 한 단어로는 생각이 안 납니다. affection(애정)? attachment(애착)? 딱 이거다 싶은 게 하나도 없네요.", en: "Yeah, I’ve been getting that question a lot, but I can’t really think of a single good expression. Affection? Attachment? Nothing seems quite right." },
        { week: 13, source: "Day063 교재3", ko: "(사무용품 회사 직원이 같은 회사 타 부서 팀장에게 보내는 이메일)\n조 팀장님께\n잠깐 시간 되시면, 배송 문제 좀 도와주실 수 있을까요? 저희가 어쩌다가 며칠 동안 배송하는 걸 깜박했고요, 배송일을 약속한 것이 목요일인데 그때까지 고객에게 물건을 배송할 방법이 생각나지 않습니다.", en: "Mr. Cho,\nIf you have a moment, I could use your help with a shipping problem. We accidentally forgot to send a package out for several days, and now I can’t think of a way to get it to the customer by Thursday, which is our guaranteed delivery date." },
        { week: 13, source: "Day063 교재4", ko: "A: 이제 구인 공고 올리셨나요?", en: "Have you gotten around to posting that job opening yet?" },
        { week: 13, source: "Day063 교재4", ko: "B: 죄송해요. 정말 깜박했어요.", en: "Oh, I’m sorry. That slipped my mind." },
        { week: 13, source: "Day063 교재4", ko: "잘 기억이 안 나.", en: "I don’t quite remember." },
        { week: 13, source: "Day063 교재4", ko: "나 공과금 안 낸 거 이제 생각났네.", en: "It just occurred to me that I didn’t pay the bill." },
        { week: 13, source: "Day063 교재4", ko: "방금 든 생각인데요. 교사로 일할 때 학생들 대부분이 꿈은 없고 공부에만 전념했던 것 같네요.", en: "It just occurred to me that, when I worked as a teacher, most of my students didn’t have any dreams, and only focused on studying." },
        { week: 13, source: "Day063 대표", ko: "이 말을 어떻게 꺼내야 할지.", en: "I can’t think of the right thing to say." },
        { week: 13, source: "Day064 교재1", ko: "그래서 내가 다른 재즈 페스티벌에 안 가는 거야. 그나저나 넌 재즈 좋아해?", en: "That’s why I’ll never go to another Jazz Festival. Do you like jazz, by the way?" },
        { week: 13, source: "Day064 교재1", ko: "이 방에는 두 개의 트윈 침대가 구비되어 있습니다. 참고로 해변도 너무 잘 보입니다.", en: "The room comes with two twin beds. You’ll also have a great view of the beach, by the way." },
        { week: 13, source: "Day064 교재1", ko: "제 친구가 트레이너를 구하고 있어요. 참고로 제 친구는 싱글이에요.", en: "I have a friend who’s looking for a trainer. He’s single, by the way." },
        { week: 13, source: "Day064 교재1", ko: "Mark랑 Mindy 먹을 음식도 주문해야 해. 그나저나 그 친구들은 언제 도착한대?", en: "We’ll just have to order something for Mark and Mindy. When are they coming, by the way?" },
        { week: 13, source: "Day064 교재2", ko: "나랑 같이 요가 수업 받을래? 친구를 소개하면 할인받을 수 있거든.", en: "Do you want to join this yoga class with me? I can get a discount for referring a friend." },
        { week: 13, source: "Day064 교재2", ko: "생각해 볼게. 유연성을 좀 기르긴 해야 해. 근데 선생님 귀여우셔?", en: "I’ll think about it. I do need to work on my flexibility. By the way, is the instructor cute?" },
        { week: 13, source: "Day064 교재2", ko: "아직 만나는 사람 없지? 내 친구 Samantha 소개해 줄까? 네 또래인 데다 엄청 착해.", en: "You’re still single, right? Can I set you up with my friend, Samantha? She’s your age and really kind." },
        { week: 13, source: "Day064 교재2", ko: "좋아! 그나저나 Samantha MBTI가 뭔지 알아?", en: "Sounds great! By the way, do you know Samantha’s MBTI?" },
        { week: 13, source: "Day064 교재2", ko: "안녕하세요. 벤츠 신모델 정보 좀 알고 싶어서요.", en: "Hi there. I’d like some more information on the new Mercedes model." },
        { week: 13, source: "Day064 교재2", ko: "물론이죠. 전부 말씀드릴게요. 그나저나 지금 타는 차량 종류가 어떤 거세요?", en: "Sure, I can tell you all about it. Which make of car are you currently driving, by the way?" },
        { week: 13, source: "Day064 교재3", ko: "어젯밤에 나랑 놀아 줘서 고마워! 나는 너무 재미있었는데 너도 그랬으면 좋겠어. 그나저나 회사 안 늦었어? 너 택시 타다가 넘어질 뻔해서 좀 걱정되더라고.", en: "Thanks for hanging out with me last night! I had a great time and I hope you felt the same way. Btw, did you make it to work on time? I was a little worried after you almost fell getting into a cab." },
        { week: 13, source: "Day064 교재4", ko: "A: Greg, 비 오니?", en: "Is it raining, Greg?" },
        { week: 13, source: "Day064 교재4", ko: "B: 아니, 그래도 비옷 챙기렴. 비 올지도 모르잖아.", en: "No, but bring a raincoat anyway. It might rain." },
        { week: 13, source: "Day064 교재4", ko: "A: 어디로 2차를 가야 할지 모르겠네. 주변에 내가 제일 좋아하는 바는 벌써 영업이 끝났거든.", en: "I don’t know where a good place would be to keep drinking. My favorite bar around here is already closed." },
        { week: 13, source: "Day064 교재4", ko: "B: 사실, 괜찮아. 어차피 나 지금 집에 가서 자야 하거든.", en: "Actually, it’s okay. It’s about time for me to get home and go to bed anyway." },
        { week: 13, source: "Day064 교재4", ko: "파리 물가가 비싸긴 하지. 그래도 많은 사람들이 파리에서 휴가를 즐기고 싶어 해.", en: "Paris is expensive, but many people would like to vacation there, anyway." },
        { week: 13, source: "Day064 대표", ko: "새해가 코앞이네. 그나저나 너 부모님 댁에 갈 거야?", en: "New Year’s is just around the corner. Are you going to your parent’s house, by the way?" },
        { week: 13, source: "Day065 교재1", ko: "너 남대문 열린 거 아니?", en: "Are you aware your zipper is down?" },
        { week: 13, source: "Day065 교재1", ko: "너 이에 뭐 낀 거 알아?", en: "Are you aware there is something in your teeth?" },
        { week: 13, source: "Day065 교재1", ko: "이 좌석이 예약석인 줄을 몰랐습니다.", en: "I wasn’t aware that this table was reserved." },
        { week: 13, source: "Day065 교재1", ko: "너 아는지 모르겠는데, 화장실 세면대 막혔어.", en: "I don’t know if you’re aware of this, but the bathroom sink is clogged." },
        { week: 13, source: "Day065 교재1", ko: "네가 아는지 모르겠지만, 수지 동생이 많이 아파.", en: "I don’t know if you’re aware of it, but Suzie’s brother has been seriously ill." },
        { week: 13, source: "Day065 교재2", ko: "셔츠 주머니에 얼룩 묻은 거 아세요?", en: "Are you aware that you have a stain on your shirt pocket?" },
        { week: 13, source: "Day065 교재2", ko: "네, 알고 있는데 지금은 어떻게 할 수가 없어요. 여분 셔츠를 사무실에 하나 둬야겠군요.", en: "Yeah, I know, but there’s nothing I can do about it right now. I think I should keep an extra shirt in my office." },
        { week: 13, source: "Day065 교재2", ko: "김 군과의 면접은 생각보다 별로였어.", en: "I wasn’t very impressed with Mr. Kim’s interview." },
        { week: 13, source: "Day065 교재2", ko: "진짜로? 그 친구 배경을 모르나 보네? 해외 유학도 간 적이 없거든.", en: "Oh, really? Aren’t you aware of his background? He’s never studied abroad." },
        { week: 13, source: "Day065 교재2", ko: "저 사실 남자 친구랑 왔는데요.", en: "I’m actually here with my boyfriend." },
        { week: 13, source: "Day065 교재2", ko: "아, 죄송합니다. 일행이 있는 줄은 몰랐네요.", en: "Oh, I’m sorry. I wasn’t aware you were with someone." },
        { week: 13, source: "Day065 교재3", ko: "안녕하세요, 고객님,\n혹시 모르고 계실까 봐 말씀드리자면, 고객님이 선결제한 데이터를 다 쓰셨습니다. 추가 데이터를 구매하기 바랍니다. 그렇지 않으면 10일 자정부터 서비스가 중단됩니다.\nGT 고객 서비스", en: "Dear customer,\nIn case you aren’t aware, you have used up all of your pre-paid data. Please purchase additional data credit. Otherwise, your service will be suspended starting at midnight on the 10th.\nGT Customer Service" },
        { week: 13, source: "Day065 교재4", ko: "지퍼가 열렸네.", en: "Your fly is open." },
        { week: 13, source: "Day065 교재4", ko: "내가 너를 잃는 것 같은 느낌이 들어.", en: "I feel like I’m losing you." },
        { week: 13, source: "Day065 대표", ko: "시간 가는 줄도 몰랐네.", en: "I wasn’t aware of the time." },

        // Week 14
        { week: 14, source: "Day066 교재1", ko: "(그룹 콜(단체 통화) 상황에서) 이제 전화를 끊어야 할 듯하네요.", en: "I’m afraid we’ll have to let you go." },
        { week: 14, source: "Day066 교재1", ko: "벌써 밤 11시네. 전화 끊어야겠다.", en: "It’s already 11 p.m. I think I will have to let you go." },
        { week: 14, source: "Day066 교재1", ko: "전화 끊어야 할 듯해. 나 버스 타거든.", en: "I think I will have to let you go. I’m getting on the bus." },
        { week: 14, source: "Day066 교재1", ko: "전화 끊어야겠다. 다른 전화가 들어와서.", en: "I’ll have to let you go. I’m getting another call." },
        { week: 14, source: "Day066 교재1", ko: "(줌 회의 중에) 이 회의 바로 다음에 다른 회의가 잡혀 있어서, 죄송하지만 여기서 마쳐야 할 것 같습니다.", en: "I have another meeting scheduled right after this, so I’m afraid I’ll have to let you go." },
        { week: 14, source: "Day066 교재2", ko: "음, 엄마, 전화 끊어도 될까요? 출근 준비를 해야 해서요.", en: "Well, Mom, is it alright if I let you go? I should start getting ready for work." },
        { week: 14, source: "Day066 교재2", ko: "당연하지, 얘야. 전화 고마워. 회사에서 좋은 하루 보내고.", en: "Of course, Honey! Thanks for calling. Have a great day at work." },
        { week: 14, source: "Day066 교재2", ko: "미안한데, 전화가 또 들어오네. 잠깐 끊어도 될까?", en: "Sorry, I’m getting another call. Can I let you go for now?" },
        { week: 14, source: "Day066 교재2", ko: "응. 통화 끝나면 바로 다시 전화 줘.", en: "Okay, but please call me back right away when you’re done." },
        { week: 14, source: "Day066 교재2", ko: "비번 리셋을 했는데도 여전히 이메일 접속이 안 됩니다.", en: "Even after I reset my password, I still can’t get into my email account." },
        { week: 14, source: "Day066 교재2", ko: "알겠습니다, 신 과장님. 해결책 찾는 데 시간이 좀 걸릴 것 같으니 지금은 전화 끊고 방법 찾으면 제가 다시 전화드리는 게 어떨까요?", en: "Okay, Ms. Shin. It’s probably going to take me some time to figure out a solution, so how about I let you go and then call you back when I’m done?" },
        { week: 14, source: "Day066 교재3", ko: "(마이애미에 거주하는 미국인 부모님이 서울에 사는 딸에게 하는 톡 대화 중)\n시간이 많이 늦었으니 들어가 봐. 우리가 곧 서울 가니까! 마이애미에서 뭐 사 오라고 할 것 있으면, 우리 비행기 타기 전에 문자 주렴.", en: "It’s getting pretty late here, so I will have to let you go. We’ll be there in Seoul before you know it, though! Text me before the flight if you need anything from Miami." },
        { week: 14, source: "Day066 교재4", ko: "나 아직 사무실이야. 아무래도 오늘은 못 갈 거 같아.", en: "I’m still in the office. I don’t think I can make it today." },
        { week: 14, source: "Day066 교재4", ko: "접속 장애로 인해 오전 내내 폴더에 접속을 할 수가 없네요.", en: "Due to connection issues, I’ve been unable to get into the folder all morning." },
        { week: 14, source: "Day066 교재4", ko: "제 네이버 계정에 접속이 안 되는데 왜 그런지 모르겠어요.", en: "I can’t get into my Naver account, but I don’t know why." },
        { week: 14, source: "Day066 대표", ko: "이제 그만 들어가 보렴.", en: "I think I will have to let you go." },
        { week: 14, source: "Day067 교재1", ko: "한 정거장만 더 가면 돼. 곧 도착해!", en: "I’m only one stop away. I’ll be there soon!" },
        { week: 14, source: "Day067 교재1", ko: "주말이 이틀밖에 안 남았는데, 아직 계획이 없어. 나랑 서울 숲 근처에서 뭐 할래?", en: "The weekend is only two days away, but I don’t have any plans yet. Do you want to do something with me around Seoul Forest?" },
        { week: 14, source: "Day067 교재1", ko: "여자 친구 생일이 일주일밖에 안 남았다니. 뭘 해 줘야 할지 모르겠어.", en: "I can’t believe my girlfriend’s birthday is only a week away. I still don’t know what to get her." },
        { week: 14, source: "Day067 교재1", ko: "밸런타인데이가 며칠 안 남았네. 아내를 놀라게 해 주고 싶은데, 뭐가 제일 좋을지 고민이야.", en: "Valentine’s Day is only a few days away. I want to surprise my wife, but I still can’t figure out what would be best." },
        { week: 14, source: "Day067 교재2", ko: "기말시험이 2주밖에 안 남았어. 나 진짜 제대로 공부 시작해야 할 것 같아.", en: "My finals are only two weeks away. I’m afraid I need to really get down to studying." },
        { week: 14, source: "Day067 교재2", ko: "아, 그럼 시험 끝날 때 까지는 못 논다는 거지?", en: "Ah, so you won’t be able to hang out until after?" },
        { week: 14, source: "Day067 교재2", ko: "아내 생일이 일주일밖에 안 남았어. 그런데 뭘 사 줘야 할지 고민이야", en: "My wife’s birthday is only a week away, but I can’t figure out what to get her." },
        { week: 14, source: "Day067 교재2", ko: "있잖아, 나 지난달에 여자 친구에게 멋진 팔찌를 사 줬거든. 그 보석 브랜드 홈페이지 알려 줄게.", en: "You know, I got my girlfriend a nice bracelet last month. I’ll share the jeweler’s website with you." },
        { week: 14, source: "Day067 교재2", ko: "출간일이 한 달밖에 안 남았어요. 그런데 아직 80%도 못 끝냈어요.", en: "The release date is a month away, but I’m not even 80% finished." },
        { week: 14, source: "Day067 교재2", ko: "아, 정말요? 검수, 편집에 조판도 해야 하잖아요. 출간일을 늦추는 것도 진지하게 생각해 봐야겠네요.", en: "Oh, really? We still need to proofread, edit, and typeset. We should strongly consider pushing the date back." },
        { week: 14, source: "Day067 교재3", ko: "제품 발매일이 일주일도 안 남았고 저희 SNS가 난리가 났습니다. 각 지점에서는 충분한 물량을 확보해 주시기를 바라며, 분주한 시기를 관리하기 위해 임시직 직원을 채용하는 것도 생각해 보아야 할 것 같습니다.", en: "The launch is less than a week away, and we’re seeing a lot of excitement on our social media. I want to make sure each branch has plenty of stock. Also, we should consider hiring seasonal workers to manage the rush." },
        { week: 14, source: "Day067 교재4", ko: "저 학위 마치기까지 한 학기밖에 안 남았어요.", en: "I’m only one semester away from finishing my degree." },
        { week: 14, source: "Day067 교재4", ko: "이제 8년만 있으면 연금을 받습니다.", en: "I’m only eight years away from getting my pension." },
        { week: 14, source: "Day067 교재4", ko: "콘서트 시작까지 2시간밖에 안 남았어요.", en: "We’re only two hours away from the concert getting started." },
        { week: 14, source: "Day067 교재4", ko: "이 책 끝내는 데 딱 33일 남았어!", en: "I am only 33 days away from finishing this book!" },
        { week: 14, source: "Day067 대표", ko: "설이 일주일도 채 안 남았네.", en: "Lunar New Year is less than a week away." },
        { week: 14, source: "Day068 교재1", ko: "(공사가 지연되는 상황에서) 3개월 지연되고 있는 상태입니다.", en: "I’m afraid we are three months behind schedule." },
        { week: 14, source: "Day068 교재1", ko: "<이상한 변호사 우영우> 보고 있는데 한 3, 4화 정도 밀렸거든. 그러니까 줄거리 미리 말해서 초 치지 마.", en: "I’ve been watching Extraordinary Attorney Woo, but I’m, like, three or four episodes behind. Please don’t spoil anything." },
        { week: 14, source: "Day068 교재1", ko: "공과금이 한 번 밀리기 시작하면, 계속 밀리게 돼.", en: "Once you get behind on your bills, it can be difficult to catch up." },
        { week: 14, source: "Day068 교재1", ko: "나 숙제가 좀 밀렸어. 주말 내내 못 한 숙제를 해야 해.", en: "I’m pretty behind on homework. I’ll have to spend all weekend catching up." },
        { week: 14, source: "Day068 교재2", ko: "이런! 이번 달 전기료 좀 봐. 통장에 돈이 충분히 있는지 모르겠네.", en: "Oh man! Look at this month’s electricity bill. I’m not sure I have enough money in my checking account." },
        { week: 14, source: "Day068 교재2", ko: "우리 이미 한 달 밀렸어. 또 밀리면 전기 끊겨.", en: "You know, we’re already one month behind on payment. If we’re late again, they’re going to cut us off." },
        { week: 14, source: "Day068 교재2", ko: "안녕하세요, 수진 씨! 공부는 잘돼요? 월세 곧 입금할 건지 알고 싶어서요. 한 달 치가 밀렸거든요.", en: "Hi, Sujin! Are your studies going okay? I just wanted to ask if you’re going to transfer the rent soon. You’re one month behind on it." },
        { week: 14, source: "Day068 교재2", ko: "이런! 죄송해요. 과제를 하느라 완전히 깜박했네요.", en: "Oh my gosh! I’m so sorry. I’ve been working on some projects, and it totally slipped my mind." },
        { week: 14, source: "Day068 교재2", ko: "우리가 국세청에 소득 신고를 해야 하는지 몰랐어.", en: "I didn’t realize that we had to report our earnings to the tax office." },
        { week: 14, source: "Day068 교재2", ko: "이런! 그럼, 몇 달 정도 밀렸겠는데.", en: "Oh, no! We must be, like, a few months behind." },
        { week: 14, source: "Day068 교재3", ko: "(원어민 선생님이 과외를 받는 학생에게 보내는 메시지)\n수연 님, 제가 은행 거래내역을 확인하고 있었는데, 보니까 지난 수업료 입금한 지가 꽤 됐더라고요. 6월 23일에 입금된 것 같은데, 그럼 두 달 치 수업료가 밀린 것 같아요. 맞을까요?", en: "Sooyeon, I was just going through my bank transactions, and I found that it has been a while since your last tuition payment. I think that was on June 23rd, which would mean you’re nearly two months behind on tuition. Does that look right to you?" },
        { week: 14, source: "Day068 교재4", ko: "나 지금 터널 통과 중이야.", en: "I am going through a tunnel." },
        { week: 14, source: "Day068 교재4", ko: "요즘 Sally가 여러 가지로 힘들어.", en: "Sally is going through a lot lately." },
        { week: 14, source: "Day068 교재4", ko: "옷장을 샅샅이 뒤져 봤는데도, 결혼식에 뭐 입고 갈지를 모르겠네요.", en: "I went through my whole closet, but I can’t figure out what to wear for the wedding." },
        { week: 14, source: "Day068 대표", ko: "일이 밀려서 점심 먹을 시간도 없어.", en: "I don’t have time to grab lunch. I’m behind on work." },
        { week: 14, source: "Day069 교재1", ko: "A: 매출이 살아나고 있습니다.", en: "A: Sales are picking up." },
        { week: 14, source: "Day069 교재1", ko: "B: 확실히 말이죠.", en: "B: That’s for sure." },
        { week: 14, source: "Day069 교재1", ko: "A: 정치인들은 다 거짓말쟁이야.", en: "A: Politicians are all liars." },
        { week: 14, source: "Day069 교재1", ko: "B: 그건 확실해.", en: "B: That’s for sure." },
        { week: 14, source: "Day069 교재1", ko: "A: 우리는 이와 같은 무역 전쟁을 계속해서는 안 됩니다.", en: "A: We can’t afford to continue this trade war." },
        { week: 14, source: "Day069 교재1", ko: "B: 그 점은 분명합니다.", en: "B: That’s for sure." },
        { week: 14, source: "Day069 교재1", ko: "A: 제 남편이 바람을 피울 사람은 아니에요.", en: "A: My husband is not the kind of guy who would ever cheat." },
        { week: 14, source: "Day069 교재1", ko: "B: 그건 확실해요.", en: "B: That’s for sure." },
        { week: 14, source: "Day069 교재1", ko: "A: Jonathan은 그 정도 스펙이면 다른 직장 구하는 데 문제 없을 거야.", en: "A: Jonathan won’t have any trouble getting another job with his qualifications." },
        { week: 14, source: "Day069 교재1", ko: "B: 내 말이.", en: "B: That’s for sure." },
        { week: 14, source: "Day069 교재2", ko: "그 사람 좀 고집불통인 것 같아.", en: "I just thought he was a little stubborn." },
        { week: 14, source: "Day069 교재2", ko: "내 말이.", en: "That’s for sure." },
        { week: 14, source: "Day069 교재2", ko: "요즘은 몇몇 대기업이 우리 삶을 지배하고 있어요. 우리가 네이버와 카카오에 너무 의존하는 것 같아요.", en: "Our lives are kind of dominated now by a few huge conglomerates. I feel like we rely too much on Naver and KakaoTalk." },
        { week: 14, source: "Day069 교재2", ko: "너무 맞는 말씀입니다. 반드시 우리나라를 스타트업에게 더 환영받을 수 있는 곳으로 만들어야 해요.", en: "That’s for sure. We should definitely make Korea a more welcoming place for startups." },
        { week: 14, source: "Day069 교재2", ko: "우리 이번 프로젝트 진짜 열심히 했어요. 끝나면 연봉 인상을 요구합시다.", en: "We’ve worked so hard on this project. We should ask for a raise once it’s over." },
        { week: 14, source: "Day069 교재2", ko: "당연히 그래야죠. 우리의 가치를 이미 증명했으니까요.", en: "That’s for sure. We’ve proven our worth." },
        { week: 14, source: "Day069 교재3", ko: "George는 최고의 인사부 관리자입니다. 입사 후 30년간 적어도 신규 직원 절반을 교육한 사람이죠. 우리가 성장한 것도 이분의 공이 큽니다. 의심의 여지가 없지요!", en: "George has been a terrific human resources manager. Since he joined 30 years ago, he has helped train at least half of all new hires. Much of our growth was only possible thanks to him. That’s for sure!" },
        { week: 14, source: "Day069 교재4", ko: "전적으로 동의합니다.", en: "I couldn’t agree with you more." },
        { week: 14, source: "Day069 교재4", ko: "제 말이요. (상대의 말에 맞장구 치는 말)", en: "You can say that again." },
        { week: 14, source: "Day069 교재4", ko: "그 점에 있어서는 동의하기 힘듭니다.", en: "I can’t agree with you on that." },
        { week: 14, source: "Day069 대표", ko: "누가 아니래.", en: "That’s for sure." },
        { week: 14, source: "Day070 교재1", ko: "블랙과 화이트의 컬러 조합은 잘못될 수가 없습니다.", en: "You can’t go wrong with the color combination of black and white." },
        { week: 14, source: "Day070 교재1", ko: "어두운 회색 슈트는 언제나 옳지.", en: "You can’t go wrong with a dark gray suit." },
        { week: 14, source: "Day070 교재1", ko: "날씨 좋은 곳 원하면, 무조건 샌디에이고가 답이다.", en: "If you want good weather, you can’t go wrong with San Diego." },
        { week: 14, source: "Day070 교재1", ko: "감자와 치즈는 언제나 옳다.", en: "Potatoes and cheese. You can’t go wrong with them." },
        { week: 14, source: "Day070 교재1", ko: "BMW는 언제나 옳은 선택이지.", en: "You can never go wrong with BMW." },
        { week: 14, source: "Day070 교재2", ko: "나도 하루 종일 아무것도 못 먹었어. 넌 뭐 먹고 싶어?", en: "I haven’t eaten all day, either. What do you want?" },
        { week: 14, source: "Day070 교재2", ko: "난 고기가 너무 당기는데 한국식 바비큐는 언제나 옳지.", en: "I’m craving meat, and we can’t go wrong with Korean BBQ." },
        { week: 14, source: "Day070 교재2", ko: "20명이 오는데, 아마도 피자 다섯 판이면 충분할 듯. 무슨 피자 시켜야 할까?", en: "We have 20 people coming, so maybe five pizzas will be enough. What should we get?" },
        { week: 14, source: "Day070 교재2", ko: "치즈 페퍼로니 시키면 실패할 일이 없지.", en: "You can’t go wrong with just cheese and pepperoni." },
        { week: 14, source: "Day070 교재2", ko: "엄마. 이 의상 어때요? 회사 갈 때 입기에는 조금 그런 것 같기도 하고.", en: "Mom, what do you think of this outfit? I’m not sure if it’s really appropriate for work." },
        { week: 14, source: "Day070 교재2", ko: "한번 보자. 바지가 좀 타이트하네. 근데 상의를 블레이즈를 입었으니 괜찮을 것 같다. 그 두 조합은 언제나 옳거든.", en: "Let me see. The pants are a little tight, but you’ve got the blazer on top, which makes it alright. You can’t go wrong with that combination." },
        { week: 14, source: "Day070 교재3", ko: "어디에 투자해야 할지를 두고 아직도 고민 중이십니까? 지난 몇 년간 온갖 스타트업에 다 투자해 본 후 내린 결론은 바이오 스타트업이 가장 안전한 선택이라는 점입니다. 바이오는 실패할 일이 없다는 것이 제 생각입니다.", en: "Are you still trying to figure out where to invest your money? Having invested in all sorts of start-ups over the years, I have found that bio-startups are the safest option. In my opinion, it’s hard to go wrong with them." },
        { week: 14, source: "Day070 교재4", ko: "보통은 역까지 2~3분밖에 안 걸리는데, 항상 최소 6분은 일찍 집을 나섭니다. 혹시 모르니까 말이죠.", en: "It usually only takes two or three minutes to get to the station, but I always try to leave my place at least six minutes early, to be safe." },
        { week: 14, source: "Day070 교재4", ko: "아침에 눈이 온다더라. 혹시 모르니 버스보다는 지하철 타는 게 나을 것 같아.", en: "I heard it will snow in the morning. It might be better to take the subway rather than the bus, just to be safe." },
        { week: 14, source: "Day070 교재4", ko: "고수가 오천 원 정도 한다던데. 그래도 혹시 모르니 만 원 가져가 보려고.", en: "I heard cilantro is around 5,000 won. I’ll bring 10,000 won to be safe." },
        { week: 14, source: "Day070 대표", ko: "검은색이 진리지.", en: "You can’t go wrong with black." }
    ];

    // 영어회화 난이도 분리
    const convEasy = rawConvData.filter(item => item.source.includes('대표') || item.source.includes('교재1'));
    const convHard = rawConvData.filter(item => !(item.source.includes('대표') || item.source.includes('교재1')));

    // 퀴즈 진행 상태 변수
    let currentQuestions = [];
    let currentIndex = 0;
    let isPhrasalMode = false;
    let starredQuestions = []; 

    function shuffleArray(array) {
        let shuffled = [...array];
        for (let i = shuffled.length - 1; i > 0; i--) {
            const j = Math.floor(Math.random() * (i + 1));
            [shuffled[i], shuffled[j]] = [shuffled[j], shuffled[i]];
        }
        return shuffled;
    }

    // 선택된 주차에 맞게 필터링
    function filterByWeek(dataArray) {
        if (currentWeekFilter === 'all') {
            return dataArray.filter(item => item.week >= 13 && item.week <= 16);
        }
        return dataArray.filter(item => item.week === currentWeekFilter);
    }

    function startQuiz(mode) {
        let sourceArray = [];
        let titleMode = "";

        if (mode === 'phrasal-easy') { 
            sourceArray = phrasalEasy; isPhrasalMode = true; 
            titleMode = "🟢 구동사 순한맛 퀴즈"; 
        }
        else if (mode === 'phrasal-hard') { 
            sourceArray = phrasalHard; isPhrasalMode = true; 
            titleMode = "🔴 구동사 매운맛 퀴즈"; 
        }
        else if (mode === 'conv-easy') { 
            sourceArray = convEasy; isPhrasalMode = false; 
            titleMode = "💬 영어회화 순한맛 퀴즈"; 
        }
        else if (mode === 'conv-hard') { 
            sourceArray = convHard; isPhrasalMode = false; 
            titleMode = "🔥 영어회화 매운맛 퀴즈"; 
        }

        const filteredData = filterByWeek(sourceArray);

        if (filteredData.length === 0) {
            alert(`선택하신 주차(Week ${currentWeekFilter})에 해당하는 데이터가 아직 없습니다.`);
            return;
        }

        document.getElementById('mode-selection').classList.add('hidden');
        document.getElementById('quiz-area').classList.remove('hidden');
        
        let weekText = currentWeekFilter === 'all' ? " (Week 13~16 누적)" : ` (Week ${currentWeekFilter})`;
        document.getElementById('main-title').innerText = titleMode + weekText; 
        
        starredQuestions = []; 
        // 7문제만 추출 (데이터가 7개 미만이면 전체 추출)
        const qCount = Math.min(filteredData.length, 7);
        currentQuestions = shuffleArray(filteredData).slice(0, qCount);
        currentIndex = 0;
        
        loadQuestion();
    }

    function loadQuestion() {
        document.getElementById('answer-section').classList.add('hidden');
        document.getElementById('btn-next').classList.add('hidden');
        document.getElementById('btn-finish').classList.add('hidden');
        document.getElementById('meaning-info').classList.add('hidden');
        
        const koBox = document.getElementById('ko-box');
        koBox.style.cursor = 'pointer';
        koBox.style.pointerEvents = 'auto';

        const q = currentQuestions[currentIndex];
        document.getElementById('question-counter').innerText = `문제 ${currentIndex + 1} / ${currentQuestions.length}`;
        document.getElementById('ko-text').innerText = q.ko;
        document.getElementById('en-text').innerText = q.en;
        document.getElementById('source-info').innerText = `출처: ${q.source}`;
        
        if(isPhrasalMode && q.meaning) {
            document.getElementById('meaning-info').innerText = q.meaning;
        }

        const starBtn = document.getElementById('btn-star');
        if (starredQuestions.includes(q)) {
            starBtn.classList.add('active');
            starBtn.innerText = "⭐ 어려워요 (저장됨)";
        } else {
            starBtn.classList.remove('active');
            starBtn.innerText = "⭐ 어려워요";
        }
    }

    function showAnswer() {
        const koBox = document.getElementById('ko-box');
        koBox.style.cursor = 'default';
        koBox.style.pointerEvents = 'none';

        document.getElementById('answer-section').classList.remove('hidden');
        
        if(isPhrasalMode && currentQuestions[currentIndex].meaning) {
            document.getElementById('meaning-info').classList.remove('hidden');
        }
        
        if (currentIndex < currentQuestions.length - 1) {
            document.getElementById('btn-next').classList.remove('hidden');
        } else {
            document.getElementById('btn-finish').classList.remove('hidden');
        }
    }

    function toggleStar() {
        const q = currentQuestions[currentIndex];
        const starBtn = document.getElementById('btn-star');
        const index = starredQuestions.indexOf(q);
        
        if (index > -1) {
            starredQuestions.splice(index, 1);
            starBtn.classList.remove('active');
            starBtn.innerText = "⭐ 어려워요";
        } else {
            starredQuestions.push(q);
            starBtn.classList.add('active');
            starBtn.innerText = "⭐ 어려워요 (저장됨)";
        }
    }

    function playTTS() {
        const textToSpeak = currentQuestions[currentIndex].en;
        if ('speechSynthesis' in window) {
            window.speechSynthesis.cancel();
            const utterance = new SpeechSynthesisUtterance(textToSpeak);
            utterance.lang = 'en-US';
            utterance.rate = 0.9; 
            window.speechSynthesis.speak(utterance);
        } else {
            alert('이 브라우저에서는 음성 듣기 기능을 지원하지 않습니다.');
        }
    }

    function nextQuestion() {
        currentIndex++;
        loadQuestion();
    }

    function showReview() {
        document.getElementById('quiz-area').classList.add('hidden');
        document.getElementById('review-area').classList.remove('hidden');
        document.getElementById('main-title').innerText = "결과 및 오답 노트";

        const reviewList = document.getElementById('review-list');
        reviewList.innerHTML = '';

        if (starredQuestions.length === 0) {
            reviewList.innerHTML = `<div class="review-empty">🎉 어려운 문장이 없습니다! 완벽해요! 🎉</div>`;
        } else {
            starredQuestions.forEach((q, idx) => {
                let meaningHtml = (isPhrasalMode && q.meaning) ? `<div style="font-size: 13px; color: #b45309; background: #fef3c7; padding: 4px 8px; border-radius: 4px; display: inline-block; margin-bottom: 5px;">${q.meaning}</div>` : '';
                
                reviewList.innerHTML += `
                    <div class="review-card">
                        <div style="font-size: 12px; color: #94a3b8; margin-bottom: 5px;">${idx + 1}. 출처: ${q.source}</div>
                        ${meaningHtml}
                        <div class="review-ko">${q.ko}</div>
                        <div class="review-en">${q.en}</div>
                    </div>
                `;
            });
        }
    }

    function resetToHome() {
        document.getElementById('review-area').classList.add('hidden');
        document.getElementById('mode-selection').classList.remove('hidden');
        document.getElementById('main-title').innerText = "🚀 스피드 영어 퀴즈";
    }
</script>

</body>
</html>
