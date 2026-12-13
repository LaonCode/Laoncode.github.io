---
layout: post
title: "IDS/IPS 톺아보기 [Knights Frontier]"
date: 2026-12-14 01:30:35 +09:00
categories: ["블로그/기술문서/리서치"]
tags: ["Knights Frontier", "IDS", "IPS", "침입 탐지", "네트워크 보안"]
permalink: "/entry/IDSIPS-톺아보기-Knights-Frontier/"
legacy_url: "https://spactcodes.tistory.com/entry/IDSIPS-%ED%86%BA%EC%95%84%EB%B3%B4%EA%B8%B0-Knights-Frontier"
image: "/assets/images/posts/ids-ips-cctv-guard.webp"
---

{% raw %}
<div style="line-height:1.85; word-break:keep-all;">

<div style="border:1px solid rgba(0,113,227,.25); border-left:4px solid var(--neon-blue, #0071E3); border-radius:10px; padding:18px 22px; margin:0 0 28px; background:rgba(0,113,227,.05);">
<p style="font-family:'JetBrains Mono',monospace; font-size:13px; margin:0 0 10px; font-weight:500;"><span style="color:var(--neon-blue-deep, #0047AB);">$ cat ids_ips.txt</span></p>
<ul style="margin:0; padding-left:20px;">
<li><strong>주제:</strong> 침입 탐지 시스템(IDS)과 침입 방지 시스템(IPS)</li>
<li><strong>다루는 내용:</strong> 개념, 동작 원리, 유형, 활용 방법, 장단점, 차이점</li>
<li><strong>한 줄 요약:</strong> IDS는 보고 알리고, IPS는 보고 막는다</li>
</ul>
</div>

<div style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); border-radius:10px; padding:16px 22px; margin:0 0 36px; background:var(--bg-base, #fff);">
<p style="font-weight:bold; margin:0 0 6px;">Index</p>
<ol style="list-style:none; margin:0; padding:0;">
<li style="margin:0;"><a href="#spact-s1" style="color:inherit; text-decoration:none; display:block; padding:3px 0;"><span style="font-family:'JetBrains Mono',monospace; color:var(--neon-blue-deep, #0047AB); font-size:13px; margin-right:12px;">01</span>들어가며</a></li>
<li style="margin:0;"><a href="#spact-s2" style="color:inherit; text-decoration:none; display:block; padding:3px 0;"><span style="font-family:'JetBrains Mono',monospace; color:var(--neon-blue-deep, #0047AB); font-size:13px; margin-right:12px;">02</span>IDS/IPS란?</a></li>
<li style="margin:0;"><a href="#spact-s3" style="color:inherit; text-decoration:none; display:block; padding:3px 0;"><span style="font-family:'JetBrains Mono',monospace; color:var(--neon-blue-deep, #0047AB); font-size:13px; margin-right:12px;">03</span>동작 원리</a></li>
<li style="margin:0;"><a href="#spact-s4" style="color:inherit; text-decoration:none; display:block; padding:3px 0;"><span style="font-family:'JetBrains Mono',monospace; color:var(--neon-blue-deep, #0047AB); font-size:13px; margin-right:12px;">04</span>유형</a></li>
<li style="margin:0;"><a href="#spact-s5" style="color:inherit; text-decoration:none; display:block; padding:3px 0;"><span style="font-family:'JetBrains Mono',monospace; color:var(--neon-blue-deep, #0047AB); font-size:13px; margin-right:12px;">05</span>활용 방법</a></li>
<li style="margin:0;"><a href="#spact-s6" style="color:inherit; text-decoration:none; display:block; padding:3px 0;"><span style="font-family:'JetBrains Mono',monospace; color:var(--neon-blue-deep, #0047AB); font-size:13px; margin-right:12px;">06</span>장단점</a></li>
<li style="margin:0;"><a href="#spact-s7" style="color:inherit; text-decoration:none; display:block; padding:3px 0;"><span style="font-family:'JetBrains Mono',monospace; color:var(--neon-blue-deep, #0047AB); font-size:13px; margin-right:12px;">07</span>차이점</a></li>
<li style="margin:0;"><a href="#spact-s8" style="color:inherit; text-decoration:none; display:block; padding:3px 0;"><span style="font-family:'JetBrains Mono',monospace; color:var(--neon-blue-deep, #0047AB); font-size:13px; margin-right:12px;">08</span>마치며</a></li>
</ol>
</div>

<h2 id="spact-s1">1. 들어가며</h2>
<p>보안 장비라고 하면 흔히 방화벽을 먼저 떠올린다. 하지만 방화벽이 열어 둔 문으로 들어오는 공격까지 막으려면, 오가는 데이터의 내용을 직접 들여다보는 장비가 필요하다. 그 역할을 맡는 것이 침입 탐지 시스템(IDS)과 침입 방지 시스템(IPS)이다.</p>
<p>이 글에서는 먼저 IDS/IPS의 개념과 방화벽과의 차이를 정리한다. 이어서 동작 원리, 유형, 활용 방법, 장단점을 차례로 살펴보고, 마지막으로 IDS와 IPS가 무엇이 다른지 비교한다. 각 개념은 정확한 정의를 먼저 제시한 뒤, 누구나 이해할 수 있도록 건물 보안에 빗대어 설명한다.</p>

<h2 id="spact-s2">2. IDS/IPS란?</h2>
<p>먼저 침입이란 시스템의 기밀성, 무결성, 가용성을 침해하거나 보안 정책을 우회하려는 시도를 말한다. 침입 탐지는 컴퓨터 시스템이나 네트워크에서 발생하는 이벤트를 감시하고 분석하여 이러한 침입의 징후를 찾아내는 과정이며, 이 과정을 자동으로 수행하는 소프트웨어를 IDS(Intrusion Detection System, 침입 탐지 시스템)라고 한다. 침입 방지는 여기서 한 걸음 더 나아가 탐지한 침입을 실제로 멈추려고 시도하는 과정이다. IPS(Intrusion Prevention System, 침입 방지 시스템)는 IDS의 기능을 모두 갖추고, 침입을 차단하는 기능까지 더한 소프트웨어이다.<sup><a href="#spact-ref" style="color:var(--neon-blue-deep, #0047AB); text-decoration:none; font-size:11px; font-family:'JetBrains Mono',monospace;">[1]</a></sup></p>

<div style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); border-left:4px solid var(--neon-accent, #7C5CFF); border-radius:10px; padding:14px 20px; margin:16px 0 28px; background:rgba(124,92,255,.06);">
<p style="font-family:'JetBrains Mono',monospace; font-size:12px; margin:0 0 6px;"><span style="color:var(--neon-accent, #7C5CFF); font-weight:500;">// 쉽게 말하면</span></p>
<p style="margin:0;">건물에 비유하면 IDS는 CCTV와 관제실, IPS는 출입구를 지키는 경비원에 해당한다. CCTV는 수상한 사람을 발견해도 관제실에 알릴 뿐 직접 막지는 못한다. 반면 경비원은 그 사람을 문 앞에서 바로 돌려보낼 수 있다.</p>
</div>

<figure class="imageblock alignCenter" data-ke-mobilestyle="widthOrigin" data-origin-width="1200" data-origin-height="800"><span data-url="/assets/images/posts/ids-ips-cctv-guard.webp" data-phocus="/assets/images/posts/ids-ips-cctv-guard.webp" data-alt="IDS는 CCTV처럼 알리고, IPS는 경비원처럼 막는다"><img src="/assets/images/posts/ids-ips-cctv-guard.webp" alt="IDS는 CCTV처럼 알리고, IPS는 경비원처럼 막는다" loading="lazy" width="1200" height="800" data-origin-width="1200" data-origin-height="800"></span></figure>
<p style="text-align:center; font-size:13px; margin:-6px 0 30px;"><span style="color:var(--text-dim, #5B6B85);">그림 1. IDS는 CCTV처럼 알리고, IPS는 경비원처럼 막는다</span></p>

<h3>방화벽과의 차이</h3>
<p>침입을 탐지하고 막는다고 하면 방화벽도 떠오를 것이다. 그렇다면 방화벽과는 무엇이 다를까?</p>
<p>전통적인 방화벽은 미리 정해 둔 정책에 따라 트래픽의 통과 여부를 결정하는 접근 통제 장치이다. 이때 판단 기준은 출발지와 목적지의 IP 주소, 포트 번호, 프로토콜 같은 정보이다. 여기서 포트란 한 컴퓨터 안에서 데이터가 어떤 서비스로 가야 하는지를 구분하는 번호로, 건물의 호수와 비슷하다. 반면 IDS/IPS는 정책상 허용된 트래픽이라도 그 안에 담긴 실제 내용, 즉 페이로드(payload)까지 분석하여 공격 여부를 판단한다.</p>

<div style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); border-left:4px solid var(--neon-accent, #7C5CFF); border-radius:10px; padding:14px 20px; margin:16px 0 28px; background:rgba(124,92,255,.06);">
<p style="font-family:'JetBrains Mono',monospace; font-size:12px; margin:0 0 6px;"><span style="color:var(--neon-accent, #7C5CFF); font-weight:500;">// 쉽게 말하면</span></p>
<p style="margin:0;">네트워크에서 데이터는 패킷이라는 작은 단위로 나뉘어 전달된다. 패킷을 택배 상자에 비유하면, 방화벽은 상자에 붙은 송장만 보고 통과 여부를 정하고 IDS/IPS는 상자를 열어 내용물까지 확인한다. 웹사이트를 운영하려면 웹 서비스용 포트(80번, 443번)는 항상 열어 두어야 한다. 그래서 이 포트로 들어오는 요청에 SQL 인젝션 같은 공격 코드가 담겨 있어도, 송장이 정상이면 방화벽은 통과시킨다. IDS/IPS가 필요한 이유가 바로 여기에 있다.</p>
</div>

<figure class="imageblock alignCenter" data-ke-mobilestyle="widthOrigin" data-origin-width="1200" data-origin-height="800"><span data-url="/assets/images/posts/ids-ips-firewall-parcel.webp" data-phocus="/assets/images/posts/ids-ips-firewall-parcel.webp" data-alt="방화벽은 송장만 보고, IDS/IPS는 상자 안까지 확인한다"><img src="/assets/images/posts/ids-ips-firewall-parcel.webp" alt="방화벽은 송장만 보고, IDS/IPS는 상자 안까지 확인한다" loading="lazy" width="1200" height="800" data-origin-width="1200" data-origin-height="800"></span></figure>
<p style="text-align:center; font-size:13px; margin:-6px 0 30px;"><span style="color:var(--text-dim, #5B6B85);">그림 2. 방화벽은 송장만 보고, IDS/IPS는 상자 안까지 확인한다</span></p>

<h2 id="spact-s3">3. 동작 원리</h2>
<h3>처리 과정</h3>
<p>IDS/IPS는 일반적으로 다음 다섯 단계로 동작한다.</p>
<p style="text-align:center; margin:16px 0 24px; line-height:2.3;"><span style="display:inline-block; border:1px solid var(--border-strong, rgba(0,113,227,.45)); border-radius:999px; padding:3px 12px; margin:4px 2px; background:rgba(0,113,227,.06); font-size:13px;"><span style="font-family:'JetBrains Mono',monospace; color:var(--neon-blue-deep, #0047AB); margin-right:6px;">01</span>수집</span><span style="color:var(--text-dim, #5B6B85); margin:0 2px;">→</span><span style="display:inline-block; border:1px solid var(--border-strong, rgba(0,113,227,.45)); border-radius:999px; padding:3px 12px; margin:4px 2px; background:rgba(0,113,227,.06); font-size:13px;"><span style="font-family:'JetBrains Mono',monospace; color:var(--neon-blue-deep, #0047AB); margin-right:6px;">02</span>전처리</span><span style="color:var(--text-dim, #5B6B85); margin:0 2px;">→</span><span style="display:inline-block; border:1px solid var(--border-strong, rgba(0,113,227,.45)); border-radius:999px; padding:3px 12px; margin:4px 2px; background:rgba(0,113,227,.06); font-size:13px;"><span style="font-family:'JetBrains Mono',monospace; color:var(--neon-blue-deep, #0047AB); margin-right:6px;">03</span>분석·탐지</span><span style="color:var(--text-dim, #5B6B85); margin:0 2px;">→</span><span style="display:inline-block; border:1px solid var(--border-strong, rgba(0,113,227,.45)); border-radius:999px; padding:3px 12px; margin:4px 2px; background:rgba(0,113,227,.06); font-size:13px;"><span style="font-family:'JetBrains Mono',monospace; color:var(--neon-blue-deep, #0047AB); margin-right:6px;">04</span>대응</span><span style="color:var(--text-dim, #5B6B85); margin:0 2px;">→</span><span style="display:inline-block; border:1px solid var(--border-strong, rgba(0,113,227,.45)); border-radius:999px; padding:3px 12px; margin:4px 2px; background:rgba(0,113,227,.06); font-size:13px;"><span style="font-family:'JetBrains Mono',monospace; color:var(--neon-blue-deep, #0047AB); margin-right:6px;">05</span>기록·연동</span></p>

<p><strong style="color:var(--neon-blue-deep, #0047AB);">① 이벤트 수집</strong><br>판단에 필요한 재료를 모으는 단계이다. 네트워크를 감시하는 장비는 지나가는 패킷을 모으고, 서버에 설치하는 장비는 그 서버의 로그, 파일 변경, 실행 중인 프로그램의 활동을 모은다. CCTV가 영상을 촬영하는 단계라고 보면 된다.</p>
<p><strong style="color:var(--neon-blue-deep, #0047AB);">② 전처리(재조립·정규화)</strong><br>모은 데이터를 검사하기 좋은 형태로 다듬는 단계이다. 잘게 쪼개져 도착한 패킷을 원래 순서대로 이어 붙이고(재조립), <code>%27</code>처럼 인코딩된 문자를 원래 문자(<code>'</code>)로 되돌려 하나의 표준 형태로 맞춘다(정규화). 공격자들은 문자 인코딩을 처리하는 방식처럼 클라이언트와 서버마다 다르게 동작하는 부분을 이용해 탐지를 피하는 경우가 많다.<sup><a href="#spact-ref" style="color:var(--neon-blue-deep, #0047AB); text-decoration:none; font-size:11px; font-family:'JetBrains Mono',monospace;">[1]</a></sup> 그래서 이 단계가 허술하면 쉽게 우회당한다. 협박 편지를 한 글자씩 오려 여러 봉투에 나눠 보내도, 봉투를 모두 모아 이어 붙이면 내용을 읽을 수 있는 것과 같은 원리이다.</p>
<p><strong style="color:var(--neon-blue-deep, #0047AB);">③ 분석·탐지</strong><br>정해진 방식에 따라 공격 여부를 판정하는 단계이다. 판정 방식은 바로 아래 '탐지 방식'에서 자세히 다룬다.</p>
<p><strong style="color:var(--neon-blue-deep, #0047AB);">④ 대응</strong><br>판정 결과에 따라 조치하는 단계이다. IDS는 경보를 울리고 기록을 남기는 데서 끝나지만, IPS는 해당 패킷을 버리거나 연결을 끊는 등 직접 차단까지 한다.</p>
<p><strong style="color:var(--neon-blue-deep, #0047AB);">⑤ 기록·연동</strong><br>탐지 결과를 저장하고 다른 보안 시스템과 공유하는 단계이다. 보통 SIEM(Security Information and Event Management)으로 로그를 보내는데, SIEM은 여러 보안 장비의 로그를 한곳에 모아 함께 분석하는 시스템이다. CCTV 한 대의 영상만 보지 않고, 여러 CCTV 영상과 출입 기록을 맞춰 보며 상황을 판단하는 것과 같다.</p>

<h3>탐지 방식</h3>
<p>이제 IDS/IPS가 무엇을 기준으로 공격이라고 판단하는지 알아보자. 판단 방식은 크게 시그니처 기반 탐지, 이상 기반 탐지, 상태 기반 프로토콜 분석의 세 가지로 나뉜다.<sup><a href="#spact-ref" style="color:var(--neon-blue-deep, #0047AB); text-decoration:none; font-size:11px; font-family:'JetBrains Mono',monospace;">[1]</a></sup></p>

<h4>① 시그니처 기반 탐지(오용 탐지)</h4>
<p>시그니처 기반 탐지는 이미 알려진 위협에 해당하는 패턴, 즉 시그니처를 미리 등록해 두고 관찰된 데이터와 비교하는 방식이다. 오용 탐지(misuse detection)라고도 한다. 예를 들어 "웹 요청 주소에 union과 select라는 단어가 함께 나오면 SQL 인젝션으로 판단한다"는 규칙(룰)을 만들어 두는 식이다.</p>
<div style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); border-left:4px solid var(--neon-accent, #7C5CFF); border-radius:10px; padding:14px 20px; margin:16px 0 28px; background:rgba(124,92,255,.06);">
<p style="font-family:'JetBrains Mono',monospace; font-size:12px; margin:0 0 6px;"><span style="color:var(--neon-accent, #7C5CFF); font-weight:500;">// 쉽게 말하면</span></p>
<p style="margin:0;">지명수배 전단을 들고 지나가는 사람의 얼굴을 하나씩 대조하는 것과 같다.</p>
</div>
<figure class="imageblock alignCenter" data-ke-mobilestyle="widthOrigin" data-origin-width="1200" data-origin-height="800"><span data-url="/assets/images/posts/ids-ips-signature.webp" data-phocus="/assets/images/posts/ids-ips-signature.webp" data-alt="시그니처 기반 탐지는 알려진 공격 패턴과 대조한다"><img src="/assets/images/posts/ids-ips-signature.webp" alt="시그니처 기반 탐지는 알려진 공격 패턴과 대조한다" loading="lazy" width="1200" height="800" data-origin-width="1200" data-origin-height="800"></span></figure>
<p style="text-align:center; font-size:13px; margin:-6px 0 30px;"><span style="color:var(--text-dim, #5B6B85);">그림 3. 시그니처 기반 탐지는 알려진 공격 패턴과 대조한다</span></p>

<h4>② 이상 기반 탐지(행위 기반)</h4>
<p>이상 기반 탐지는 정상으로 간주되는 활동을 미리 정의해 두고, 실제로 관찰된 활동이 여기서 크게 벗어나는지를 확인하는 방식이다. 행위 기반 탐지라고도 하며, 정상 활동을 정의한 것을 프로파일 또는 기준선(baseline)이라고 한다. 평소 하루 10MB 정도를 외부로 보내던 서버가 새벽에 갑자기 5GB를 보내는 경우가 대표적인 탐지 대상이다.</p>
<div style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); border-left:4px solid var(--neon-accent, #7C5CFF); border-radius:10px; padding:14px 20px; margin:16px 0 28px; background:rgba(124,92,255,.06);">
<p style="font-family:'JetBrains Mono',monospace; font-size:12px; margin:0 0 6px;"><span style="color:var(--neon-accent, #7C5CFF); font-weight:500;">// 쉽게 말하면</span></p>
<p style="margin:0;">동네 사정을 잘 아는 경비원이 처음 보는 수법이라도 "평소와 다르다"는 이유만으로 이상함을 알아채는 것과 같다.</p>
</div>
<figure class="imageblock alignCenter" data-ke-mobilestyle="widthOrigin" data-origin-width="1200" data-origin-height="800"><span data-url="/assets/images/posts/ids-ips-anomaly.webp" data-phocus="/assets/images/posts/ids-ips-anomaly.webp" data-alt="이상 기반 탐지는 평소와 다른 움직임을 잡아낸다"><img src="/assets/images/posts/ids-ips-anomaly.webp" alt="이상 기반 탐지는 평소와 다른 움직임을 잡아낸다" loading="lazy" width="1200" height="800" data-origin-width="1200" data-origin-height="800"></span></figure>
<p style="text-align:center; font-size:13px; margin:-6px 0 30px;"><span style="color:var(--text-dim, #5B6B85);">그림 4. 이상 기반 탐지는 평소와 다른 움직임을 잡아낸다</span></p>

<h4>③ 상태 기반 프로토콜 분석</h4>
<p>상태 기반 프로토콜 분석은 일반적으로 정상이라고 인정되는 프로토콜 동작을 미리 정의해 두고, 실제 통신이 이에 맞는지 비교하는 방식이다. 프로토콜이란 통신할 때 지켜야 하는 규칙으로, 그 정상적인 순서와 형식은 RFC라는 인터넷 표준 문서에 정해져 있다. 이 방식은 연결이 어느 단계까지 진행되었는지, 즉 상태를 추적하기 때문에 '상태 기반'이라는 이름이 붙었다. 예를 들어 로그인을 하지 않았는데 로그인한 사용자만 쓸 수 있는 명령이 나오거나, 요청 헤더가 표준보다 비정상적으로 길면 공격으로 의심한다.</p>
<div style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); border-left:4px solid var(--neon-accent, #7C5CFF); border-radius:10px; padding:14px 20px; margin:16px 0 28px; background:rgba(124,92,255,.06);">
<p style="font-family:'JetBrains Mono',monospace; font-size:12px; margin:0 0 6px;"><span style="color:var(--neon-accent, #7C5CFF); font-weight:500;">// 쉽게 말하면</span></p>
<p style="margin:0;">경기 규칙집을 든 심판이 반칙을 잡아내는 것과 같다.</p>
</div>
<figure class="imageblock alignCenter" data-ke-mobilestyle="widthOrigin" data-origin-width="1200" data-origin-height="800"><span data-url="/assets/images/posts/ids-ips-protocol-referee.webp" data-phocus="/assets/images/posts/ids-ips-protocol-referee.webp" data-alt="상태 기반 프로토콜 분석은 통신 규칙을 어기는 반칙을 잡는다"><img src="/assets/images/posts/ids-ips-protocol-referee.webp" alt="상태 기반 프로토콜 분석은 통신 규칙을 어기는 반칙을 잡는다" loading="lazy" width="1200" height="800" data-origin-width="1200" data-origin-height="800"></span></figure>
<p style="text-align:center; font-size:13px; margin:-6px 0 30px;"><span style="color:var(--text-dim, #5B6B85);">그림 5. 상태 기반 프로토콜 분석은 통신 규칙을 어기는 반칙을 잡는다</span></p>
<p>실제 제품은 대부분 이 세 가지 방식을 함께 사용한다.</p>

<h3>판정 결과와 튜닝</h3>
<p>다음으로 판정 결과와 튜닝에 대해 살펴보자. IDS/IPS의 판정 결과는 실제 상황과 경보 여부에 따라 네 가지로 나뉜다. 실제 공격을 공격으로 판정하면 정탐(True Positive)이고, 정상 활동을 정상으로 판정하면 정상 판정(True Negative)이다. 반대로 정상 활동을 공격으로 잘못 판정하면 오탐(False Positive), 실제 공격을 찾아내지 못하면 미탐(False Negative)이라고 한다. 그리고 탐지 정확도를 높이기 위해 설정을 조정하는 작업을 튜닝이라고 한다.<sup><a href="#spact-ref" style="color:var(--neon-blue-deep, #0047AB); text-decoration:none; font-size:11px; font-family:'JetBrains Mono',monospace;">[1]</a></sup></p>
<div style="overflow-x:auto; margin:14px 0 28px;">
<table style="width:100%; border-collapse:collapse; font-size:14px;">
<thead><tr>
<th style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px; background:rgba(0,113,227,.08); color:var(--text-main, #10182B); text-align:left; font-size:14px; white-space:nowrap;">구분</th>
<th style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px; background:rgba(0,113,227,.08); color:var(--text-main, #10182B); text-align:left; font-size:14px;">실제로 공격</th>
<th style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px; background:rgba(0,113,227,.08); color:var(--text-main, #10182B); text-align:left; font-size:14px;">실제로 정상</th>
</tr></thead>
<tbody>
<tr>
<td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px; white-space:nowrap;"><strong style="color:var(--neon-blue-deep, #0047AB);">경보 발생</strong></td>
<td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">정탐(True Positive)</td>
<td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">오탐(False Positive)</td>
</tr>
<tr>
<td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px; white-space:nowrap;"><strong style="color:var(--neon-blue-deep, #0047AB);">경보 없음</strong></td>
<td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">미탐(False Negative)</td>
<td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">정상 판정(True Negative)</td>
</tr>
</tbody>
</table>
</div>
<div style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); border-left:4px solid var(--neon-accent, #7C5CFF); border-radius:10px; padding:14px 20px; margin:16px 0 28px; background:rgba(124,92,255,.06);">
<p style="font-family:'JetBrains Mono',monospace; font-size:12px; margin:0 0 6px;"><span style="color:var(--neon-accent, #7C5CFF); font-weight:500;">// 쉽게 말하면</span></p>
<p style="margin:0;">화재경보기를 떠올리면 된다. 생선 굽는 연기에 경보가 울리는 것이 오탐이고, 실제로 불이 났는데 경보가 울리지 않는 것이 미탐이다. 경보기를 예민하게 맞추면 불을 놓치는 일은 줄지만 쓸데없이 울리는 일이 늘고, 둔하게 맞추면 그 반대가 된다. 경보가 너무 자주 울리면 사람들이 경보 자체를 무시하게 되는데, 이를 경보 피로라고 한다. 튜닝은 이 사이에서 적절한 균형을 찾는 작업이다.</p>
</div>

<h2 id="spact-s4">4. 유형</h2>
<p>IDS/IPS는 무엇을 감시하는지, 어떤 방식으로 판단하는지, 탐지한 뒤 무엇을 하는지에 따라 나눌 수 있다.</p>

<h3>감시 대상에 따른 분류</h3>
<p>감시 대상에 따라서는 네트워크 기반, 무선, 네트워크 행위 분석, 호스트 기반의 네 가지로 나뉜다.<sup><a href="#spact-ref" style="color:var(--neon-blue-deep, #0047AB); text-decoration:none; font-size:11px; font-family:'JetBrains Mono',monospace;">[1]</a></sup></p>
<p><strong style="color:var(--neon-blue-deep, #0047AB);">네트워크 기반 IDS/IPS(NIDS/NIPS)</strong>는 특정 네트워크 구간이나 장비를 오가는 트래픽을 감시하면서, 네트워크와 애플리케이션 프로토콜의 활동을 분석한다. 장비 한 대로 그 구간을 지나는 모든 통신을 볼 수 있어서, 건물 정문 앞에 설치한 CCTV와 비슷하다. 포트 스캔(어떤 포트가 열려 있는지 차례로 두드려 보는 정찰 행위)이나 취약점 공격 시도를 잡는 데 주로 쓰인다. 대표적인 오픈소스 도구로 Snort와 Suricata가 있다.</p>
<p><strong style="color:var(--neon-blue-deep, #0047AB);">무선 IDS/IPS(WIDS/WIPS)</strong>는 무선 네트워크의 트래픽을 감시하면서, 무선 통신 규칙 자체에서 일어나는 의심스러운 활동을 분석한다. 그보다 위 계층의 프로토콜은 분석하지 않는다. 회사의 허가 없이 설치된 무선 공유기(불법 AP)나, 회사 와이파이 이름을 흉내 내어 사용자를 속이는 가짜 공유기(Evil Twin)를 찾아내는 것이 대표적인 역할이다. 건물 주변의 전파만 지켜보는 감시원이라고 할 수 있다.</p>
<p><strong style="color:var(--neon-blue-deep, #0047AB);">네트워크 행위 분석(NBA, Network Behavior Analysis)</strong>은 트래픽을 살펴 비정상적인 흐름을 만들어 내는 위협을 찾으며, DDoS 공격과 일부 악성 코드가 대표적인 탐지 대상이다. DDoS(분산 서비스 거부) 공격은 여러 곳에서 한꺼번에 대량의 트래픽을 보내 서비스를 마비시키는 공격이다. NBA는 패킷의 내용 대신 누가 누구와 얼마나 자주, 얼마나 많이 통신했는지 같은 흐름을 본다. 출입자의 가방은 열어 보지 않지만 "오늘따라 특정 출입구에 사람이 몰렸다"는 것은 알아채는 관리사무소와 같다.</p>
<p><strong style="color:var(--neon-blue-deep, #0047AB);">호스트 기반 IDS/IPS(HIDS/HIPS)</strong>는 하나의 호스트가 어떤 상태인지, 그 안에서 어떤 일이 일어나는지를 감시한다. 여기서 호스트란 서버나 PC 같은 컴퓨터 한 대를 말한다. 중요 파일이 바뀌었는지, 웹셸(해커가 서버를 원격으로 조종하려고 몰래 올리는 파일)이 생겼는지, 누군가 관리자 권한을 얻으려 하는지 등을 본다. 건물 정문이 아니라 각 사무실 안에 설치한 보안 센서라고 생각하면 된다. 대표적인 도구로 OSSEC과 Wazuh가 있다.</p>

<div style="overflow-x:auto; margin:14px 0 28px;">
<table style="width:100%; border-collapse:collapse; font-size:14px;">
<thead><tr>
<th style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px; background:rgba(0,113,227,.08); color:var(--text-main, #10182B); text-align:left; font-size:14px; white-space:nowrap;">유형</th>
<th style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px; background:rgba(0,113,227,.08); color:var(--text-main, #10182B); text-align:left; font-size:14px;">감시하는 것</th>
<th style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px; background:rgba(0,113,227,.08); color:var(--text-main, #10182B); text-align:left; font-size:14px;">비유</th>
<th style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px; background:rgba(0,113,227,.08); color:var(--text-main, #10182B); text-align:left; font-size:14px;">대표 도구</th>
</tr></thead>
<tbody>
<tr>
<td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px; white-space:nowrap;"><strong style="color:var(--neon-blue-deep, #0047AB);">네트워크 기반</strong><br>NIDS/NIPS</td>
<td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">네트워크 구간을 오가는 트래픽</td>
<td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">건물 정문 앞 CCTV</td>
<td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">Snort, Suricata</td>
</tr>
<tr>
<td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px; white-space:nowrap;"><strong style="color:var(--neon-blue-deep, #0047AB);">무선</strong><br>WIDS/WIPS</td>
<td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">무선 트래픽과 무선 통신 규칙</td>
<td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">건물 주변 전파를 지켜보는 감시원</td>
<td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">무선 보안 전용 장비</td>
</tr>
<tr>
<td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px; white-space:nowrap;"><strong style="color:var(--neon-blue-deep, #0047AB);">네트워크 행위 분석</strong><br>NBA</td>
<td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">트래픽의 흐름(누가, 누구와, 얼마나)</td>
<td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">출입 통계를 보는 관리사무소</td>
<td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">플로우(NetFlow) 분석 도구</td>
</tr>
<tr>
<td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px; white-space:nowrap;"><strong style="color:var(--neon-blue-deep, #0047AB);">호스트 기반</strong><br>HIDS/HIPS</td>
<td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">서버·PC 한 대의 상태와 내부 활동</td>
<td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">각 사무실 안의 보안 센서</td>
<td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">OSSEC, Wazuh</td>
</tr>
</tbody>
</table>
</div>

<h3>탐지 방식에 따른 분류</h3>
<p>앞의 '탐지 방식'에서 설명한 판정 방식에 따라 오용 탐지형(시그니처 기반)과 이상 탐지형으로 나누기도 한다. 간단히 말해 알려진 나쁜 것을 찾느냐, 평소와 다른 것을 찾느냐의 차이이다. 실제 제품은 대부분 여러 방식을 함께 쓰는 하이브리드형이다.</p>

<h3>대응 능력에 따른 분류</h3>
<p>탐지한 뒤 경보만 보내면 IDS, 차단까지 시도하면 IPS로 구분한다. 두 기능을 함께 가리킬 때는 IDPS(Intrusion Detection and Prevention System)라는 말을 쓰기도 한다. 다만 둘은 완전히 다른 제품이라기보다 연결 방식과 설정이 다른 경우가 많다. 예를 들어 Suricata는 같은 프로그램을 IDS로도, IPS로도 운영할 수 있다.</p>

<h2 id="spact-s5">5. 활용 방법</h2>
<h3>배치 위치</h3>
<p>IDS/IPS를 어디에 둘지는 네트워크에 연결하는 방식과 함께 정해진다. 연결 방식에는 인라인(In-line)과 패시브(Passive) 두 가지가 있다. 인라인 방식은 트래픽이 지나가는 길목에 장비를 직접 놓는 것으로, 모든 트래픽이 장비를 거쳐 가기 때문에 공격을 차단할 수 있다. IPS가 이 방식을 사용하며, 주로 인터넷과 내부망 사이처럼 네트워크가 나뉘는 경계에 둔다. 반면 패시브 방식은 길목 옆에 장비를 두고 트래픽의 복사본만 받아 분석하는 것으로, 통신에 영향을 주지 않지만 직접 차단하지는 못한다. IDS가 이 방식을 사용하며, DMZ나 내부망처럼 감시가 필요한 구간에 둔다. 여기서 DMZ란 웹 서버처럼 외부에 공개해야 하는 서버를 내부망과 분리해 둔 구역을 말한다.<sup><a href="#spact-ref" style="color:var(--neon-blue-deep, #0047AB); text-decoration:none; font-size:11px; font-family:'JetBrains Mono',monospace;">[1]</a></sup></p>

<div style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); border-radius:10px; padding:14px 20px; margin:16px 0 24px; background:var(--bg-base, #fff);">
<p style="font-family:'JetBrains Mono',monospace; font-size:12px; margin:0 0 4px;"><span style="color:var(--neon-blue-deep, #0047AB); font-weight:500;">inline</span><span style="color:var(--text-dim, #5B6B85);">  // 길 위에서 막는다 (IPS)</span></p>
<p style="margin:0 0 14px; line-height:2.3;"><span style="display:inline-block; border:1px solid var(--border-dim, rgba(0,113,227,.18)); border-radius:6px; padding:2px 10px; margin:2px; font-size:13px;">인터넷</span><span style="color:var(--text-dim, #5B6B85); margin:0 4px;">→</span><span style="display:inline-block; border:1px solid var(--border-dim, rgba(0,113,227,.18)); border-radius:6px; padding:2px 10px; margin:2px; font-size:13px;">방화벽</span><span style="color:var(--text-dim, #5B6B85); margin:0 4px;">→</span><span style="display:inline-block; border:1px solid var(--neon-blue, #0071E3); border-radius:6px; padding:2px 10px; margin:2px; font-size:13px; background:rgba(0,113,227,.12);"><strong>IPS</strong></span><span style="color:var(--text-dim, #5B6B85); margin:0 4px;">→</span><span style="display:inline-block; border:1px solid var(--border-dim, rgba(0,113,227,.18)); border-radius:6px; padding:2px 10px; margin:2px; font-size:13px;">내부망</span></p>
<p style="font-family:'JetBrains Mono',monospace; font-size:12px; margin:0 0 4px;"><span style="color:var(--neon-accent, #7C5CFF); font-weight:500;">passive</span><span style="color:var(--text-dim, #5B6B85);">  // 길 옆에서 지켜본다 (IDS)</span></p>
<p style="margin:0; line-height:2.3;"><span style="display:inline-block; border:1px solid var(--border-dim, rgba(0,113,227,.18)); border-radius:6px; padding:2px 10px; margin:2px; font-size:13px;">스위치</span><span style="color:var(--text-dim, #5B6B85); margin:0 4px;">⇢ 복사본 ⇢</span><span style="display:inline-block; border:1px solid var(--neon-accent, #7C5CFF); border-radius:6px; padding:2px 10px; margin:2px; font-size:13px; background:rgba(124,92,255,.10);"><strong>IDS</strong></span><span style="color:var(--text-dim, #5B6B85); margin:0 4px;">→</span><span style="display:inline-block; border:1px solid var(--border-dim, rgba(0,113,227,.18)); border-radius:6px; padding:2px 10px; margin:2px; font-size:13px;">관리자 경보</span></p>
</div>

<div style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); border-left:4px solid var(--neon-accent, #7C5CFF); border-radius:10px; padding:14px 20px; margin:16px 0 28px; background:rgba(124,92,255,.06);">
<p style="font-family:'JetBrains Mono',monospace; font-size:12px; margin:0 0 6px;"><span style="color:var(--neon-accent, #7C5CFF); font-weight:500;">// 쉽게 말하면</span></p>
<p style="margin:0;">경비원은 출입구 한가운데 서 있어야 사람을 막을 수 있지만, CCTV는 옆에서 지켜보기만 하면 되는 것과 같다.</p>
</div>
<p>이와 함께 데이터베이스 서버처럼 공격당했을 때 피해가 큰 서버에는 호스트 기반 IDS를 따로 설치한다. 네트워크 장비가 보지 못하는 서버 내부의 활동까지 감시하기 위해서이다.</p>

<h3>IDS가 트래픽 복사본을 받는 방법</h3>
<p>패시브 방식의 IDS는 길목 옆에 있으므로 트래픽의 복사본을 따로 받아야 한다. 그렇다면 복사본은 어떻게 받을 수 있을까? 대표적인 방법으로는 SPAN, 네트워크 TAP, IDS 로드 밸런서가 있다.<sup><a href="#spact-ref" style="color:var(--neon-blue-deep, #0047AB); text-decoration:none; font-size:11px; font-family:'JetBrains Mono',monospace;">[1]</a></sup></p>
<p><strong style="color:var(--neon-blue-deep, #0047AB);">SPAN(포트 미러링)</strong>은 스위치의 설정을 바꿔, 특정 포트를 오가는 트래픽을 복사해서 IDS 쪽 포트로 보내 주는 방식이다. 스위치란 여러 장비를 연결하고 데이터를 알맞은 곳으로 전달해 주는 네트워크 장비를 말한다. 이 방식은 간편하고 저렴하지만, 스위치 설정이 잘못되면 일부 트래픽이 보이지 않을 수 있고, 부하가 크면 트래픽을 놓치거나 포트가 꺼질 수 있다.</p>
<p><strong style="color:var(--neon-blue-deep, #0047AB);">네트워크 TAP</strong>은 회선에 직접 연결하는 전용 장비로, 지나가는 트래픽 전체를 복사해 준다. 다만 따로 구매해야 하고, 설치할 때 보통 잠시 통신이 끊긴다.</p>
<p><strong style="color:var(--neon-blue-deep, #0047AB);">IDS 로드 밸런서</strong>는 여러 곳에서 받은 트래픽을 모아 규칙에 따라 여러 대의 IDS에 나눠 주는 장비이다. 다만 한 공격의 여러 단계가 서로 다른 IDS로 흩어지면 탐지 정확도가 떨어질 수 있다.</p>
<div style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); border-left:4px solid var(--neon-accent, #7C5CFF); border-radius:10px; padding:14px 20px; margin:16px 0 28px; background:rgba(124,92,255,.06);">
<p style="font-family:'JetBrains Mono',monospace; font-size:12px; margin:0 0 6px;"><span style="color:var(--neon-accent, #7C5CFF); font-weight:500;">// 쉽게 말하면</span></p>
<p style="margin:0;">SPAN은 비용은 들지 않지만 바쁠 때 빠뜨리는 방식이고, TAP은 비용이 들지만 빠뜨리지 않는 방식이다. 로드 밸런서는 일이 너무 많을 때 여러 사람에게 나눠 맡기는 방식이다.</p>
</div>

<h3>IPS의 대응 기법</h3>
<p>IPS가 공격을 탐지했을 때 취하는 대응은 세 가지로 나눌 수 있다. 첫째는 공격 자체를 멈추는 것으로, 연결을 끊거나 공격자 또는 공격 대상에 대한 접근을 막는다. 둘째는 주변 보안 환경을 바꾸는 것으로, 방화벽이나 라우터의 설정을 바꿔 같은 공격이 다시 들어오지 못하게 한다. 라우터는 데이터가 목적지까지 가는 경로를 정해 주는 네트워크 장비이다. 셋째는 공격 내용을 바꾸는 것으로, 감염된 첨부 파일처럼 악성인 부분만 지우거나 다른 내용으로 바꾼다.<sup><a href="#spact-ref" style="color:var(--neon-blue-deep, #0047AB); text-decoration:none; font-size:11px; font-family:'JetBrains Mono',monospace;">[1]</a></sup></p>
<div style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); border-left:4px solid var(--neon-accent, #7C5CFF); border-radius:10px; padding:14px 20px; margin:16px 0 28px; background:rgba(124,92,255,.06);">
<p style="font-family:'JetBrains Mono',monospace; font-size:12px; margin:0 0 6px;"><span style="color:var(--neon-accent, #7C5CFF); font-weight:500;">// 쉽게 말하면</span></p>
<p style="margin:0;">경비원에 비유하면 각각 수상한 사람을 돌려보내는 것, 정문 차단기에 "이 차량은 앞으로 막아 달라"고 알려 주는 것, 가방에서 위험한 물건만 빼고 들여보내는 것에 해당한다.</p>
</div>

<h3>도입과 튜닝</h3>
<p>IDS/IPS는 설치하자마자 차단 기능을 켜지 않는 것이 일반적이다. 처음에는 탐지 모드로만 운영하면서 어떤 경보가 오탐인지 분석하고, 튜닝으로 불필요한 경보를 줄인 뒤, 신뢰도가 높은 규칙부터 차단 모드로 바꾼다. 처음부터 차단을 켜면 오탐 하나 때문에 정상 고객의 결제 요청이 막히는 것처럼 서비스 장애가 일어날 수 있기 때문이다.</p>
<div style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); border-left:4px solid var(--neon-accent, #7C5CFF); border-radius:10px; padding:14px 20px; margin:16px 0 28px; background:rgba(124,92,255,.06);">
<p style="font-family:'JetBrains Mono',monospace; font-size:12px; margin:0 0 6px;"><span style="color:var(--neon-accent, #7C5CFF); font-weight:500;">// 쉽게 말하면</span></p>
<p style="margin:0;">새로 뽑은 경비원에게 처음부터 출입을 막을 권한을 주지 않고, 한동안 수상한 사람을 보고만 하게 하다가 판단이 정확해진 뒤에 권한을 주는 것과 같다.</p>
</div>
<p>튜닝의 대표적인 방법은 다음과 같다.</p>
<ul>
<li><strong>예외 등록:</strong> 보안팀이 쓰는 취약점 점검 도구는 실제 공격과 똑같은 요청을 보내므로, 그 도구의 IP는 예외로 등록한다.</li>
<li><strong>불필요한 규칙 끄기:</strong> 리눅스 서버만 쓰는 환경에서 윈도 서버를 노리는 규칙을 켜 두면 오탐만 늘어나므로, 우리 환경과 관계없는 규칙은 끈다.</li>
<li><strong>임계값 조정:</strong> "로그인 실패 5회"처럼 너무 예민한 기준은 "1분에 30회"처럼 현실에 맞게 조정한다.</li>
</ul>

<h3>운영 방법</h3>
<p>경보가 울리면 그 경보 하나만 보고 판단하지 않는다. SIEM에서 같은 시각의 방화벽, 웹 서버, 데이터베이스 기록과 함께 분석하여 실제 공격인지 확인한다. 예를 들어 "SQL 인젝션 의심" 경보가 울렸다면, 그 요청에 웹 서버가 성공으로 응답했는지 오류로 응답했는지, 데이터베이스에서 이상한 명령이 실행되었는지를 확인한다. 공격이 성공했다면 서버를 격리하고 피해를 조사하는 사고 대응에 들어간다. 실패한 공격이라면 공격자의 IP를 차단하고, 오탐이었다면 해당 규칙을 고친다.</p>

<h3>탐지 규칙 예시</h3>
<p>이번에는 실제 탐지 규칙이 어떻게 생겼는지 오픈소스 IDS/IPS인 Suricata의 규칙으로 살펴보자. 보기 쉽게 줄을 나눴으며, 실제 규칙 파일에는 한 줄로 적는다.</p>
<pre id="code_1797179700000" class="bash" data-ke-language="bash" data-ke-type="codeblock"><code>alert http any any -&gt; $HOME_NET any (
    msg:"Possible SQLi - UNION SELECT in URI";
    flow:established,to_server;
    http.uri;
    content:"union"; nocase;
    content:"select"; nocase; distance:0;
    sid:1000001; rev:1;
)</code></pre>
<div style="overflow-x:auto; margin:14px 0 28px;">
<table style="width:100%; border-collapse:collapse; font-size:14px;">
<thead><tr>
<th style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px; background:rgba(0,113,227,.08); color:var(--text-main, #10182B); text-align:left; font-size:14px; white-space:nowrap;">구성 요소</th>
<th style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px; background:rgba(0,113,227,.08); color:var(--text-main, #10182B); text-align:left; font-size:14px;">의미</th>
</tr></thead>
<tbody>
<tr><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px; white-space:nowrap;"><code style="font-family:'JetBrains Mono',monospace; font-size:.9em; background:var(--bg-panel-2, #EEF4FF); border:1px solid var(--border-dim, rgba(0,113,227,.18)); border-radius:4px; padding:2px 6px; color:var(--neon-blue-deep, #0047AB);">alert</code></td><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">규칙에 걸리면 경보를 남긴다. <code style="font-family:'JetBrains Mono',monospace; font-size:.9em; background:var(--bg-panel-2, #EEF4FF); border:1px solid var(--border-dim, rgba(0,113,227,.18)); border-radius:4px; padding:2px 6px; color:var(--neon-blue-deep, #0047AB);">drop</code>으로 바꾸고 인라인 방식으로 운영하면 차단한다</td></tr>
<tr><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px; white-space:nowrap;"><code style="font-family:'JetBrains Mono',monospace; font-size:.9em; background:var(--bg-panel-2, #EEF4FF); border:1px solid var(--border-dim, rgba(0,113,227,.18)); border-radius:4px; padding:2px 6px; color:var(--neon-blue-deep, #0047AB);">http any any -&gt; $HOME_NET any</code></td><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">어디서 오든 우리 네트워크로 들어오는 HTTP 통신을 검사한다</td></tr>
<tr><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px; white-space:nowrap;"><code style="font-family:'JetBrains Mono',monospace; font-size:.9em; background:var(--bg-panel-2, #EEF4FF); border:1px solid var(--border-dim, rgba(0,113,227,.18)); border-radius:4px; padding:2px 6px; color:var(--neon-blue-deep, #0047AB);">msg</code></td><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">경보에 표시할 메시지</td></tr>
<tr><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px; white-space:nowrap;"><code style="font-family:'JetBrains Mono',monospace; font-size:.9em; background:var(--bg-panel-2, #EEF4FF); border:1px solid var(--border-dim, rgba(0,113,227,.18)); border-radius:4px; padding:2px 6px; color:var(--neon-blue-deep, #0047AB);">flow:established,to_server</code></td><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">연결이 맺어진 뒤 사용자가 서버로 보내는 방향만 검사한다</td></tr>
<tr><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px; white-space:nowrap;"><code style="font-family:'JetBrains Mono',monospace; font-size:.9em; background:var(--bg-panel-2, #EEF4FF); border:1px solid var(--border-dim, rgba(0,113,227,.18)); border-radius:4px; padding:2px 6px; color:var(--neon-blue-deep, #0047AB);">http.uri</code></td><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">뒤에 오는 검사를 웹 요청 주소(URI)에만 적용한다</td></tr>
<tr><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px; white-space:nowrap;"><code style="font-family:'JetBrains Mono',monospace; font-size:.9em; background:var(--bg-panel-2, #EEF4FF); border:1px solid var(--border-dim, rgba(0,113,227,.18)); border-radius:4px; padding:2px 6px; color:var(--neon-blue-deep, #0047AB);">content</code>, <code style="font-family:'JetBrains Mono',monospace; font-size:.9em; background:var(--bg-panel-2, #EEF4FF); border:1px solid var(--border-dim, rgba(0,113,227,.18)); border-radius:4px; padding:2px 6px; color:var(--neon-blue-deep, #0047AB);">nocase</code>, <code style="font-family:'JetBrains Mono',monospace; font-size:.9em; background:var(--bg-panel-2, #EEF4FF); border:1px solid var(--border-dim, rgba(0,113,227,.18)); border-radius:4px; padding:2px 6px; color:var(--neon-blue-deep, #0047AB);">distance:0</code></td><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">대소문자 구분 없이 union을 찾고, 그 뒤에 select가 나오는지 확인한다</td></tr>
<tr><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px; white-space:nowrap;"><code style="font-family:'JetBrains Mono',monospace; font-size:.9em; background:var(--bg-panel-2, #EEF4FF); border:1px solid var(--border-dim, rgba(0,113,227,.18)); border-radius:4px; padding:2px 6px; color:var(--neon-blue-deep, #0047AB);">sid</code>, <code style="font-family:'JetBrains Mono',monospace; font-size:.9em; background:var(--bg-panel-2, #EEF4FF); border:1px solid var(--border-dim, rgba(0,113,227,.18)); border-radius:4px; padding:2px 6px; color:var(--neon-blue-deep, #0047AB);">rev</code></td><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">규칙의 고유 번호와 수정 번호</td></tr>
</tbody>
</table>
</div>
<p>정리하면 이 규칙은 우리 네트워크로 들어오는 웹 요청의 주소에 union과 select가 차례로 나오면, 대소문자와 관계없이 경보를 울리라는 뜻이다. 다만 'european union select committee'처럼 단어가 우연히 겹친 정상 검색어에도 반응한다. 시그니처 기반 탐지에서 오탐이 왜 생기는지 함께 보여 주는 예이다.</p>

<h2 id="spact-s6">6. 장단점</h2>
<h3>탐지 방식별 장단점</h3>
<p><strong style="color:var(--neon-blue-deep, #0047AB);">시그니처 기반 탐지</strong>는 이미 알려진 위협을 매우 효과적으로 잡아내지만, 처음 등장한 위협은 거의 잡지 못한다.<sup><a href="#spact-ref" style="color:var(--neon-blue-deep, #0047AB); text-decoration:none; font-size:11px; font-family:'JetBrains Mono',monospace;">[1]</a></sup> 어떤 규칙에 걸렸는지가 분명해서 탐지 이유를 설명하기 쉽다는 장점도 있다. 반면 기존 공격을 조금 바꾼 변종이나 제로데이 공격에 약하다. 제로데이 공격이란 아직 알려지지 않아 방어책이 없는 취약점을 노리는 공격을 말한다. 지명수배 전단에 있는 범인은 확실히 잡지만, 전단에 없는 새 범인이나 변장한 범인은 그냥 지나치는 셈이다.</p>
<p><strong style="color:var(--neon-blue-deep, #0047AB);">이상 기반 탐지</strong>는 처음 보는 위협도 효과적으로 잡을 수 있다는 것이 가장 큰 장점이다. 그러나 오탐이 많고, 정상 기준을 학습하는 기간에 악성 활동이 섞이면 그것까지 정상으로 받아들이는 문제가 있다. 이벤트 날 접속자가 몰리는 것처럼 평소와 다르지만 정상인 상황도 공격으로 판단하기 쉽기 때문이다.</p>
<p><strong style="color:var(--neon-blue-deep, #0047AB);">상태 기반 프로토콜 분석</strong>은 통신이 어느 단계까지 진행되었는지 이해하고 추적할 수 있다. 하지만 자원을 매우 많이 쓰고, 정상 프로토콜 규칙을 어기지 않는 공격은 잡지 못한다. 정상적으로 로그인한 뒤 권한을 악용하는 공격이 그 예이다. 반칙은 잘 잡지만, 규칙을 지키면서 하는 나쁜 행동까지는 잡지 못하는 심판과 같다.</p>

<h3>IDS와 IPS의 장단점</h3>
<p>IDS는 트래픽의 복사본만 보기 때문에 통신 속도에 영향을 주지 않고, 장비가 고장 나도 통신은 정상적으로 이루어진다. 오탐이 나도 불필요한 경보가 하나 생길 뿐 서비스가 막히지는 않는다. 또 공격 기록을 남겨 사후 분석과 증거 확보에 유리하다. 그러나 패시브 방식은 트래픽이 목적지에 닿는 것을 확실하게 막지 못하므로, 사람이 경보를 확인하고 대응할 때까지 공격이 계속 진행된다. 새벽에 들어온 공격을 아침에 확인한다면 이미 피해가 생긴 뒤일 수 있다.</p>
<p>IPS는 공격이 들어오는 순간 자동으로 차단하므로 사람보다 훨씬 빠르게 대응한다. 또한 서버의 취약점을 당장 패치(보안 업데이트)하기 어려울 때, 그 취약점을 노리는 공격을 IPS 규칙으로 먼저 막아 두는 가상 패치 역할도 할 수 있다. 하지만 모든 트래픽을 검사한 뒤 내보내므로 약간의 지연이 생기고, 오탐이 곧 정상 사용자의 차단으로 이어진다. 장비가 고장 나면 길목이 막혀 통신 전체가 끊길 수도 있다. 그래서 고장 났을 때 검사 없이 통과시킬지(Fail-open), 모두 차단할지(Fail-closed)를 미리 정해 두어야 한다. 서비스 유지가 더 중요하면 Fail-open을, 보안이 더 중요하면 Fail-closed를 택한다.</p>
<div style="overflow-x:auto; margin:14px 0 28px;">
<table style="width:100%; border-collapse:collapse; font-size:14px;">
<thead><tr>
<th style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px; background:rgba(0,113,227,.08); color:var(--text-main, #10182B); text-align:left; font-size:14px; white-space:nowrap;">구분</th>
<th style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px; background:rgba(0,113,227,.08); color:var(--text-main, #10182B); text-align:left; font-size:14px;">장점</th>
<th style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px; background:rgba(0,113,227,.08); color:var(--text-main, #10182B); text-align:left; font-size:14px;">단점</th>
</tr></thead>
<tbody>
<tr>
<td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px; white-space:nowrap;"><strong style="color:var(--neon-blue-deep, #0047AB);">IDS</strong></td>
<td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">통신 지연이 없고, 고장 나도 통신에 영향이 없다. 사후 분석과 증거 확보에 유리하다</td>
<td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">직접 막지 못해서, 사람이 대응할 때까지 공격이 계속된다</td>
</tr>
<tr>
<td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px; white-space:nowrap;"><strong style="color:var(--neon-blue-deep, #0047AB);">IPS</strong></td>
<td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">공격을 실시간으로 자동 차단하고, 가상 패치 역할도 한다</td>
<td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">지연이 생기고, 오탐이나 고장이 곧 서비스 장애로 이어질 수 있다</td>
</tr>
</tbody>
</table>
</div>
<p>정리하면 IDS는 안전하지만 대응이 느리고, IPS는 빠르지만 실수하면 정상 사용자까지 막는다.</p>

<h3>감시 대상별 장단점</h3>
<p><strong style="color:var(--neon-blue-deep, #0047AB);">네트워크 기반</strong>은 장비 한 대로 한 구간 전체를 감시할 수 있어 효율적이다. 그러나 VPN, HTTPS, SSH처럼 암호화된 통신 안에서 일어나는 공격은 탐지하지 못한다.<sup><a href="#spact-ref" style="color:var(--neon-blue-deep, #0047AB); text-decoration:none; font-size:11px; font-family:'JetBrains Mono',monospace;">[1]</a></sup> 암호화된 통신은 자물쇠를 채운 상자와 같아서, 길목에서는 상자를 열어 볼 수 없기 때문이다.</p>
<p><strong style="color:var(--neon-blue-deep, #0047AB);">호스트 기반</strong>은 서버나 PC 안에 설치되므로, 네트워크 장비가 볼 수 없는 경우에도 암호화가 풀린 상태의 활동을 감시할 수 있다. 상자가 집 안에 들어와 자물쇠가 풀린 뒤에 내용을 확인하는 셈이다. 대신 서버마다 따로 설치하고 관리해야 하며, 공격자가 서버를 장악하면 그 안의 HIDS도 함께 무력화될 수 있다. 그래서 실무에서는 두 방식을 함께 써서 서로의 빈틈을 메운다.</p>

<h3>공통 한계점</h3>
<p>모든 IDS/IPS에 공통으로 해당하는 한계도 있다.</p>
<ol>
<li><strong>암호화된 트래픽:</strong> 앞에서 본 것처럼 암호화된 트래픽의 내용은 네트워크에서 확인하기 어렵다.</li>
<li><strong>회피 기법:</strong> 공격자는 공격을 쪼개거나, 인코딩하거나, 알아보기 어렵게 꼬아 놓는(난독화) 방식으로 새로운 회피 기법을 계속 만들어 낸다.</li>
<li><strong>성능:</strong> 트래픽이 많아질수록 검사 속도가 따라가지 못해 병목이 생긴다.</li>
<li><strong>운영 인력:</strong> 튜닝과 관제를 맡을 사람이 없으면 오탐 경보만 쌓이고 실제 효과는 거의 없다.</li>
</ol>
<p>결국 IDS/IPS는 설치하면 끝나는 장비가 아니라, 꾸준히 관리해야 제 역할을 하는 장비이다.</p>

<h2 id="spact-s7">7. 차이점</h2>
<h3>기능의 차이</h3>
<p>IDS와 IPS의 가장 근본적인 차이는 탐지 능력이 아니라 대응 능력에 있다. IPS는 IDS의 탐지 기능을 모두 갖추고, 여기에 차단 기능을 더한 것이다. 즉 IDS는 "보고 알린다"에서 끝나고, IPS는 "보고 막는다"까지 한다.</p>

<h3>연결 방식의 차이</h3>
<p>이 기능의 차이는 연결 방식의 차이에서 비롯된다. 앞의 '배치 위치'에서 본 것처럼 IPS는 트래픽이 반드시 거쳐 가는 길목에 놓이는 인라인 방식이고, IDS는 길목 옆에서 복사본만 받는 패시브 방식이다. 길 위에 서 있으니 막을 수 있지만 통행을 느리게 만들고, 쓰러지면 길 자체가 막힌다. 길 옆에 서 있으니 통행에 방해는 되지 않지만 직접 막을 수는 없다. 지연, 장애 시 영향, 오탐의 결과 같은 나머지 차이도 모두 이 위치에서 나온다.</p>

<h3>방화벽과의 비교</h3>
<p>방화벽, IDS, IPS를 함께 비교하면 각자의 역할이 더 분명해진다. 방화벽은 송장(IP, 포트)을 보고 정해진 정책에 따라 통과 여부를 정하는 정문 차단기이다. IDS는 내용물까지 살펴 이상을 알리는 CCTV이고, IPS는 내용물까지 살펴 직접 막는 경비원이다. 세 장비는 서로를 대신하는 것이 아니라, 단계별로 역할을 나눠 함께 쓰인다. 다만 최근에는 방화벽에 IPS 기능을 합친 차세대 방화벽(NGFW, Next-Generation Firewall)도 많이 쓰이기 때문에, 실제 장비에서는 이 경계가 섞여 있기도 하다.</p>
<div style="overflow-x:auto; margin:14px 0 28px;">
<table style="width:100%; border-collapse:collapse; font-size:14px;">
<thead><tr>
<th style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px; background:rgba(0,113,227,.08); color:var(--text-main, #10182B); text-align:left; font-size:14px; white-space:nowrap;">구분</th>
<th style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px; background:rgba(0,113,227,.08); color:var(--text-main, #10182B); text-align:left; font-size:14px;">방화벽(전통적)</th>
<th style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px; background:rgba(0,113,227,.08); color:var(--text-main, #10182B); text-align:left; font-size:14px;">IDS</th>
<th style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px; background:rgba(0,113,227,.08); color:var(--text-main, #10182B); text-align:left; font-size:14px;">IPS</th>
</tr></thead>
<tbody>
<tr><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px; white-space:nowrap;"><strong style="color:var(--neon-blue-deep, #0047AB);">비유</strong></td><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">정문 차단기</td><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">CCTV와 관제실</td><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">출입구 경비원</td></tr>
<tr><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px; white-space:nowrap;"><strong style="color:var(--neon-blue-deep, #0047AB);">검사 대상</strong></td><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">IP, 포트, 프로토콜</td><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">내용물(페이로드)과 행위까지</td><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">내용물(페이로드)과 행위까지</td></tr>
<tr><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px; white-space:nowrap;"><strong style="color:var(--neon-blue-deep, #0047AB);">대응</strong></td><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">허용 또는 차단</td><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">경보, 기록</td><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">경보, 기록, 차단</td></tr>
<tr><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px; white-space:nowrap;"><strong style="color:var(--neon-blue-deep, #0047AB);">연결 방식</strong></td><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">길목(인라인)</td><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">길목 옆(패시브)</td><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">길목(인라인)</td></tr>
<tr><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px; white-space:nowrap;"><strong style="color:var(--neon-blue-deep, #0047AB);">대응 시점</strong></td><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">즉시</td><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">사람이 확인한 뒤</td><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">탐지 즉시</td></tr>
<tr><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px; white-space:nowrap;"><strong style="color:var(--neon-blue-deep, #0047AB);">통신 지연</strong></td><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">적음</td><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">없음</td><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">있음</td></tr>
<tr><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px; white-space:nowrap;"><strong style="color:var(--neon-blue-deep, #0047AB);">장비 고장 시</strong></td><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">통신 중단 가능</td><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">감시만 중단</td><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">통신 중단 가능</td></tr>
<tr><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px; white-space:nowrap;"><strong style="color:var(--neon-blue-deep, #0047AB);">오탐의 결과</strong></td><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">정상 트래픽 차단</td><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">불필요한 경보</td><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">정상 트래픽 차단</td></tr>
<tr><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px; white-space:nowrap;"><strong style="color:var(--neon-blue-deep, #0047AB);">주요 위치</strong></td><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">네트워크 경계</td><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">DMZ, 내부망</td><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">네트워크 경계</td></tr>
</tbody>
</table>
</div>

<h2 id="spact-s8">8. 마치며</h2>
<p>지금까지 IDS/IPS의 개념부터 동작 원리, 유형, 활용 방법, 장단점, 차이점까지 살펴보았다. 핵심을 정리하면 다음과 같다.</p>
<div style="border:1px solid rgba(0,113,227,.25); border-left:4px solid var(--neon-blue, #0071E3); border-radius:10px; padding:18px 22px; margin:16px 0 28px; background:rgba(0,113,227,.05);">
<p style="font-family:'JetBrains Mono',monospace; font-size:13px; margin:0 0 10px; font-weight:500;"><span style="color:var(--neon-blue-deep, #0047AB);">$ cat summary.txt</span></p>
<ul style="margin:0; padding-left:20px;">
<li><strong>개념:</strong> IDS는 침입을 탐지해 알리고, IPS는 탐지한 침입을 직접 차단한다.</li>
<li><strong>동작 원리:</strong> 데이터를 수집하고 정규화한 뒤, 시그니처, 이상 행위, 프로토콜 규칙으로 공격 여부를 판정한다.</li>
<li><strong>유형:</strong> 감시 대상에 따라 네트워크 기반, 무선, 네트워크 행위 분석, 호스트 기반으로 나뉜다.</li>
<li><strong>활용:</strong> 막아야 할 경계에는 인라인 IPS를, 지켜볼 구간에는 패시브 IDS를 두고, 탐지 모드에서 튜닝한 뒤 차단으로 넘어간다.</li>
<li><strong>차이:</strong> IPS는 IDS에 차단 기능을 더한 것이며, 나머지 차이는 대부분 인라인이냐 패시브냐에서 나온다.</li>
</ul>
</div>
<p>IDS/IPS는 설치하는 순간 완성되는 장비가 아니다. 방화벽, 호스트 보안, SIEM과 역할을 나누고, 사람이 꾸준히 튜닝하고 관제할 때 비로소 제 역할을 한다. 결국 탄탄한 보안은 장비 하나가 아니라 여러 겹의 방어와 그것을 운영하는 사람에게서 나온다고 할 수 있다.</p>

<h3>새로 알게 된 점과 느낀 점</h3>
<p>IDS/IPS를 정리하기 전까지 나는 침입을 탐지하고 막는 장비는 방화벽 정도밖에 없다고 생각했다. 그래서 방화벽이 보지 못하는 내용물까지 검사하는 IDS/IPS라는 시스템이 따로 있다는 사실이 놀라웠다. 이번 정리를 계기로 기존의 생각을 바로잡고 새로운 지식을 얻을 수 있어서 좋았다.</p>
<p>또한 침입을 탐지하고 막는 방식을 이해하려면 네트워크 지식이 중요하다는 것을 알게 되었다. 전처리, 상태 기반 프로토콜 분석, Suricata 규칙의 <code>flow:established</code> 옵션은 모두 TCP/IP와 3-Way Handshake를 알아야 제대로 이해할 수 있는 내용이었다. 학과 공부에서 배운 이론이 실제 공격과 방어에서 어떻게 쓰이는지 직접 확인할 수 있었다.</p>

<h3>앞으로 해 보고 싶은 것</h3>
<p>장단점을 정리하면서 각 방식이 어떤 문제점을 갖고 있는지 파악하게 되었다. 앞으로는 여기서 한 걸음 더 나아가, 장점은 어떻게 하면 더 극대화할 수 있는지, 단점은 어떻게 하면 해결할 수 있는지를 알아보고 싶다. 예를 들어 오탐 문제나 암호화된 트래픽을 확인하기 어려운 한계 같은 단점을 실제로는 어떻게 보완하는지 찾아보는 것이다.</p>

<div style="border-top:1px dashed rgba(0,113,227,.25); margin:40px 0 8px;"></div>
<p id="spact-ref" style="font-size:14px; margin:0 0 6px;"><strong>참고문헌</strong></p>
<p style="font-size:14px; margin:0;"><span style="color:var(--text-dim, #5B6B85);">[1] Scarfone, K., Mell, P., Guide to Intrusion Detection and Prevention Systems (IDPS), NIST SP 800-94, National Institute of Standards and Technology, 2007.</span></p>


</div>
{% endraw %}
