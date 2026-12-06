---
title: "19. 리차드 스톨만과 자유소프트웨어 이야기"
date: "2026-12-06"
image: feature.webp
description: "해커 집단: 유닉스 공동체와 ITS 공동체. 해커 공동체는 크게 유닉스 공동체와 ITS 공동체의 두 흐름으로 나눠 볼 수 있다. 이번 이야기에서는 ITS 공동체의 공유 문화를 이어간 리차드 스톨만을 소개한다."
tags: GNU, ITS, PDP, RMS, WIKI
draft: false
comicTypography:
  desktopRem: 1.24
  mobileRem: 1.1
comicMaxWidth: 794
comicBreakpoint: 768
---


:::panel id="ep19-title" title="true" rounded="true" style="border-width: 3px;border-color: black;"

# 리차드 스톨만과 자유 소프트웨어 이야기

## 해커 집단: 유닉스 공동체와 ITS 공동체

![MIT AI Lab과 벨 연구소·버클리의 해커들을 대비한 그림. 자유 소프트웨어 운동과 FSF, 유닉스 공동체에서 이어진 화살표가 리눅스로 이어진다.](images/hacker-communities.ko.webp "size:90%")

<!-- dialogue: its-community-label -->

> 우리는 ITS!

<!-- /dialogue -->

해커 공동체는 크게 두 부류로 나눠 볼 수 있다. AT&T와 UC 버클리 대학을 근거지로 한 유닉스 공동체와 MIT AI Lab이 중심이 된 [ITS](https://en.wikipedia.org/wiki/Incompatible_Timesharing_System) 공동체가 있다. 두 공동체는 서로 비슷한 부분이 많은데, 우선 초기 구성원들이 [멀틱스](https://ko.wikipedia.org/wiki/%EB%A9%80%ED%8B%B1%EC%8A%A4) 개발에 참여한 경험이 있다는 것과 모두 멀틱스 개발에 회의를 느끼고 독자적인 OS를 PDP에서 구현했다는 부분이다. [\[3\]][reference-3] [\[9\]][reference-9] 차이라고 하면, 유닉스 공동체는 운영체제 기술의 발전에 큰 영향을 주었고, ITS 공동체는 해커, 자유 소프트웨어, 위키 등 해커 문화와 철학에 영향을 주었다. [\[3\]][reference-3] 리누스 토발즈는 기술적으로는 유닉스를 참고해서 리눅스 커널을 만들었고, 리차드 스톨만의 지휘 아래 개발한 GNU 소프트웨어를 사용했다. [\[11\]][reference-11] 또한 리눅스 커널에는 1992년부터 GPL 라이선스가 적용되었는데, 이는 ITS 공동체의 소프트웨어 공유 문화를 이어간 자유 소프트웨어 철학이 반영된 결과물이다. [\[4\]][reference-4] [\[12\]][reference-12] 어찌 보면 이들 두 진영이 결합한 산물이 오늘날의 GNU/Linux 시스템이라고 볼 수 있다. 이번 이야기에서는 ITS 공동체의 공유 문화를 이어간 [리차드 스톨만](https://ko.wikipedia.org/wiki/%EB%A6%AC%EC%B2%98%EB%93%9C_%EC%8A%A4%ED%86%A8%EB%A8%BC)(이하 RMS)을 소개하려 한다.

:::

## 리차드 스톨만


::::panels columns="2"

:::panel rounded="true" style="border-width: 3px;border-color: black;"

RMS는 어린 시절 여름 캠프에서 컴퓨터 설명서를 읽고 종이에 코딩을 시작했으나, 실제 컴퓨터를 사용한 것은 고등학생 때였다. [\[6\]][reference-6] 이후, 하버드 대학에서 물리학을 전공하던 중, 1971년 MIT 인공지능 연구소에서 프로그래머로 일하기 시작한다. 학부를 마친 그는 MIT의 물리학 대학원에 진학했지만, 학위를 마치지 않고 프로그래밍에 전념한다. [\[6\]][reference-6] [\[8\]][reference-8]

![리차드 스톨만이 대형 컴퓨터 앞에서 조작 장치에 손을 뻗는다.](images/joining-ai-lab.webp)

:::

:::panel rounded="true" style="border-width: 3px;border-color: black;"

그 당시 MIT 인공지능 연구소는 DEC에서 만든 PDP-10이라는 컴퓨터를 사용하고 있었다. 이들은 DEC에서 제공하는 OS 대신, PDP-6에서 개발을 시작한 [ITS(Incompatible Timesharing System)](https://en.wikipedia.org/wiki/Incompatible_Timesharing_System)라는 시분할 운영체제를 어셈블리어로 개발해 PDP-10에서도 사용하고 있었다. [\[3\]][reference-3]

![해커가 PDP 컴퓨터 앞에 앉아 종이에 글을 쓴다.](images/its-pdp10.ko.webp)

<!-- dialogue: hacker-its-assembly -->

> 어셈블리어로\
> ITS를 만들고 있지요

<!-- /dialogue -->

:::

::::


::::panels columns="2"

:::panel rounded="true" style="border-width: 3px;border-color: black;"

당시 ITS 운영체제는 독특한 사용자 환경을 제공했다. 초기에는 누구나 시스템에 암호 없이 로그인할 수 있었고, 문서와 소스 코드를 포함한 모든 파일을 편집할 수 있었다.

![한 사용자가 단말기 앞에서 ITS의 암호와 파일 편집 정책에 놀란다.](images/its-terminals.ko.webp)

<!-- dialogue: user-no-password -->

> 암호가 없네

<!-- /dialogue -->

<!-- dialogue: user-editable-files -->

> 파일은 누구나 편집이 가능하네

<!-- /dialogue -->

:::

:::panel rounded="true" style="border-width: 3px;border-color: black;"

그리고 ITS 컴퓨터들은 초기 인터넷의 형태인 아파넷(ARPAnet)을 통해 다른 대학의 해커들과 연결되어 있었다. 이러한 ITS 공동체의 개발 문화는 나중에 자유/오픈소스 소프트웨어, [오픈 디자인](https://en.wikipedia.org/wiki/Open_design), [위키 운동](https://ko.wikipedia.org/wiki/%EC%9C%84%ED%82%A4)에 영향을 주었다 [\[3\]][reference-3].

![다른 대학의 사용자가 ITS에 접속하며, 단말기가 MIT AI Lab의 PDP-10과 ARPAnet으로 연결된다.](images/arpanet-community.webp)

:::

::::


::::panels columns="2"

:::panel rounded="true" style="border-width: 3px;border-color: black;"

당시 RMS도 ITS 개발에 참여하고 있었다. 그러던 어느 날, 제록스 레이저 프린터가 연구소에 들어왔다.

![스톨만이 제록스 레이저 프린터에서 나온 종이를 살펴본다.](images/printer-output.ko.webp)

<!-- dialogue: rms-printer-impressed -->

> 직선이 직선으로.. 초당 한장씩 인쇄가.. 감동이군

<!-- /dialogue -->

:::

:::panel rounded="true" style="border-width: 3px;border-color: black;"

레이저 프린터의 성능은 감동적이었다. 하지만 그런 감동도 잠시뿐, 가끔 종이가 프린터에 걸리면 터미널에서는 알 수가 없었고, 걸린 종이를 빼기 전까지 모든 사람이 프린터를 사용할 수 없었다.

![스톨만이 프린터 앞에 서서 출력이 끝나기를 기다린다.](images/printer-waiting.ko.webp)

<!-- dialogue: rms-still-waiting -->

> 아직 인쇄가 안됐네..

<!-- /dialogue -->

:::

::::


::::panels columns="2"

:::panel rounded="true" style="border-width: 3px;border-color: black;"

결국, 인쇄 명령을 내린 후에 직접 프린터 앞에 가서 출력이 완료되기까지 기다려야 했다.

![프린터 옆의 스톨만이 난처한 표정으로 돌아본다.](images/printer-delay.ko.webp)

<!-- dialogue: rms-printer-delay -->

> 프린터 앞에서 잼이 발생하는지\
> 지켜봐야 한다니.. 한심하군..

<!-- /dialogue -->

:::

:::panel rounded="true" style="border-width: 3px;border-color: black;"

이 문제를 해결하기 위해 RMS는 작은 프로그램을 작성하여 프린터 잼이 발생하면 모든 터미널에 알림 메시지가 가도록 하였다.

![여러 사용자가 단말기 앞에 앉아 있고 한 사람이 프린터 상태를 확인한다.](images/printer-jam-alert.ko.webp)

<!-- dialogue: jam-alert-main -->

> The printer is jammed,\
> please fix it

<!-- /dialogue -->

<!-- dialogue: jam-alert-repeat -->

> The printer\
> is jammed...

<!-- /dialogue -->

:::

::::


::::panels columns="2"

:::panel rounded="true" style="border-width: 3px;border-color: black;"

프린터 제어 프로그램의 소스 코드를 구할 수 없었기 때문에 따로 프로그램을 만들었지만, 학교 내에서 상당히 유용하게 사용되었다.

![단말기 앞에 앉은 스톨만에게 동료가 말을 건넨다.](images/printer-reaction.ko.webp)

<!-- dialogue: colleague-printer-jam -->

> 아마 내 문서 때문에 프린터 잼이 발생한 것 같아

<!-- /dialogue -->

:::

:::panel rounded="true" style="border-width: 3px;border-color: black;"

이와 같은 일종의 해킹이 AI Lab의 상징이 되었고, 그들 스스로를 프로그래머보다 해커라고 부르기를 좋아했다.

![두 동료가 뒤에서 이야기하고 앞쪽의 스톨만은 그 말을 듣는다.](images/hacker-reputation.ko.webp)

<!-- dialogue: colleague-jam-program -->

> 그거 알아? AI Lab에서\
> 프린터 잼이 발생하면\
> 알려주는 프로그램을\
> 만들었다던데

<!-- /dialogue -->

<!-- dialogue: colleague-hackers -->

> 역시 해커들은 달라

<!-- /dialogue -->

:::

::::


::::panels columns="2"

:::panel rounded="true" style="border-width: 3px;border-color: black;"

RMS는 나중에 누군가 제록스 프린터 제어 프로그램의 소스 코드를 갖고 있는 사실을 알게 되었다.

![스톨만이 제록스 출신 연구원에 관한 동료들의 이야기를 듣고 눈을 크게 뜬다.](images/source-rumor.ko.webp)

<!-- dialogue: colleague-xerox-researcher -->

> 그거 알아? 다른 연구소에\
> 제록스에서 일하던\
> 연구원이 있다던데.

<!-- /dialogue -->

<!-- dialogue: colleague-printer-developer -->

> 레이저 프린터 개발에 참여한...

<!-- /dialogue -->

:::

:::panel rounded="true" style="border-width: 3px;border-color: black;"

그리고, 직접 개발자를 찾아서 소스코드를 복사해달라고 요청했다.

![스톨만이 돔이 있는 연구소 건물 앞에 서 있다.](images/visiting-developer.ko.webp)

<!-- dialogue: rms-find-developer -->

> 그 연구원이 여기로\
> 자리를 옮겼다고? ㅎㅎ

<!-- /dialogue -->

:::

::::


::::panels columns="2"

:::panel rounded="true" style="border-width: 3px;border-color: black;"

스톨만의 회고에 따르면, 상대는 NDA(비밀유지 협약)에 서명했기 때문에 소스 코드를 공유할 수 없다며 요청을 거절했다. [\[6\]][reference-6]

![개발자가 NDA라고 적힌 문서를 들어 보이고 스톨만이 놀란다.](images/nda-refusal.ko.webp)

<!-- dialogue: rms-angry -->

> 난 분노했지...

<!-- /dialogue -->

:::

:::panel rounded="true" style="border-width: 3px;border-color: black;"

RMS는 그가 개인적인 이유가 아닌 NDA로 인해 거부한 것이라서 더욱 심각하게 이 사실을 받아들였다. 그의 회고에서 이 사건은 훗날 자유 소프트웨어 운동을 시작하게 된 중요한 계기로 남았다. [\[4\]][reference-4] [\[6\]][reference-6]

![스톨만이 연구소 건물 앞에서 언짢은 표정으로 손을 쥔다.](images/leaving-developer.webp)

:::

::::


::::panels columns="2"

:::panel rounded="true" style="border-width: 3px;border-color: black;"

물론, 좋은 일도 있었다. MIT AI Lab에서는 PDP-11용 프로그램을 PDP-10에서 만들기 위한 크로스 어셈블러가 필요했다. 크로스 어셈블러는 다른 컴퓨터에서 실행할 기계어를 만드는 도구다. [\[6\]][reference-6]

![PDP-10과 PDP-11을 잇는 선 아래에서 스톨만이 두 컴퓨터를 활용할 방법을 고민한다.](images/pdp-network.webp)

:::

:::panel rounded="true" style="border-width: 3px;border-color: black;"

RMS는 하버드 대학의 컴퓨터 연구실에서 그 프로그램의 소스 코드를 구했다. 누가 작성했는지는 소스 코드에 적혀 있지 않았다. [\[6\]][reference-6]

![스톨만이 하버드의 기둥이 있는 건물 앞에 서 있다.](images/harvard-sharing.ko.webp)

<!-- dialogue: rms-harvard-source -->

> 소스코드 받으러 하버드대학에 왔다네.

<!-- /dialogue -->

:::

::::


::::panels columns="2"

:::panel rounded="true" style="border-width: 3px;border-color: black;"

해커들 사이에 소스 코드를 공유하는 것이 당연하던 시절이어서 쉽게 소스 코드를 구할 수 있었다. RMS는 그 소스 코드를 가져와 MIT AI Lab의 ITS에서 실행되도록 고쳤다. [\[6\]][reference-6]

![스톨만이 소스 코드가 담긴 자기 테이프를 두 손으로 들고 있다.](images/source-tape.webp "size:60%")

:::

:::panel rounded="true" style="border-width: 3px;border-color: black;"

그리고 새로운 기능까지 추가했다. 이후 연구소에서는 몇 년 동안 이 프로그램을 사용했다. [\[6\]][reference-6]

![스톨만이 단말기 앞에서 집중해서 코드를 작성하고, 옆에는 ‘폭풍코딩!’이라는 효과음이 적혀 있다.](images/improving-network.webp)

:::

::::


::::panels columns="2"

:::panel rounded="true" style="border-width: 3px;border-color: black;"

![동료가 손을 들어 스톨만에게 ITS로 옮긴 프로그램에 관해 말한다.](images/network-feedback.ko.webp)

<!-- dialogue: colleague-network-better -->

> ITS에서도 잘 동작하네요.

<!-- /dialogue -->

<!-- dialogue: rms-hacker-pride -->

> 추가한 기능도 써봐요.

<!-- /dialogue -->

:::

:::panel narration="boxed" rounded="true" style="border-width: 3px;border-color: black;"

이처럼 1970년대 프로그래머 사이에 소스 코드를 빌리는 것은 마치 이웃으로부터 망치나 설탕을 빌리는 것과 크게 다르지 않았다. [\[6\]][reference-6]

![스톨만이 다른 해커에게 테이프를 받으며 고마움을 전한다.](images/sharing-compiler.ko.webp)

<!-- dialogue: rms-compiler-thanks -->

> 소스 코드 공유해줘서 고마워요.

<!-- /dialogue -->

<!-- dialogue: hacker-my-pleasure -->

> 언제라도!

<!-- /dialogue -->

:::

::::


::::panels columns="2"

:::panel narration="boxed" rounded="true" style="border-width: 3px;border-color: black;"

하지만, 좋은 시절은 오래가지 않았다. 1980년대 초 해커들이 다른 회사로 옮기면서 ITS 공동체는 자연스럽게 해체되었다. PDP-10의 단종도 ITS의 앞날을 어둡게 했다. [\[4\]][reference-4]

![두 동료가 스톨만 옆에서 다른 직장과 컴퓨터 이야기를 나눈다.](images/departing-hackers.ko.webp)

<!-- dialogue: colleague-still-pdp10 -->

> 자네 연구소는 아직도 PDP-10을 쓰나?

<!-- /dialogue -->

<!-- dialogue: colleague-leaving-lab -->

> 리차드, 나 오늘까지 일해. 내가 하던 일 좀 맡아줘..

<!-- /dialogue -->

:::

:::panel narration="boxed" rounded="true" style="border-width: 3px;border-color: black;"

다른 연구소에서도 DEC에서 만든 VAX 같은 새 컴퓨터를 쓰기 시작했다. PDP-10용 어셈블리어로 개발된 ITS를 그대로 옮길 수는 없었다.

![스톨만이 단말기 옆에서 전화로 다른 해커와 이야기한다.](images/vax-arrival.ko.webp)

<!-- dialogue: rms-retire-its -->

> 새로운 ITS를 보여줄까?

<!-- /dialogue -->

<!-- dialogue: colleague-new-vax -->

> 괜찮아. 지난달에 VAX가 새로 들어왔어.

<!-- /dialogue -->

:::

::::


::::panels columns="2" ratios="55:45"

:::panel narration="boxed" rounded="true" style="border-width: 3px;border-color: black;"

결국, ITS를 운영할 인력이 부족해지자, MIT AI Lab은 1982년 새로 구입한 PDP-10에 DEC가 개발한 OS를 설치하기로 결정한다. [\[4\]][reference-4]

![스톨만이 연구실장의 책상 앞에 서서 운영체제 변경 소식을 듣는다.](images/nonfree-os.ko.webp)

<!-- dialogue: rms-lab-news -->

> 부르셨나요?

<!-- /dialogue -->

<!-- dialogue: lab-head-dec-os -->

> PDP-10에 DEC사 OS를 설치하기로 결정했다네

<!-- /dialogue -->

:::

:::panel rounded="true" style="border-width: 3px;border-color: black;"

하지만, 스톨만의 회고에 따르면 이 독점 운영체제를 사용하려면 소프트웨어를 다른 사람과 공유하지 않겠다는 계약 조건에 동의해야 했다. [\[4\]][reference-4]

![문서를 든 연구실 관계자가 단말기 앞의 스톨만에게 서약서 서명을 요구한다.](images/signing-nda.ko.webp)

<!-- dialogue: administrator-nda -->

> 여기 NDA에 사인하시죠.

<!-- /dialogue -->

:::

::::

::::panels columns="2"

:::panel narration="boxed" rounded="true" style="border-width: 3px;border-color: black;"

RMS는 제록스 프린터 프로그램 소스 코드 공개 문제로 인해 이러한 비공개 협약이 어떤 결과를 가져올지 예상하고 있었다.

![스톨만이 앞서 NDA를 들어 보였던 개발자를 떠올린다.](images/remembering-refusal.webp)

:::

:::panel rounded="true" style="border-width: 3px;border-color: black;"

NDA(비밀유지 협약)는 자료를 외부에 공개하지 않겠다는 약속이다. RMS에게는 소프트웨어를 쓰는 일과 이웃에게 도움을 주는 일이 서로 충돌하는 조건이었다. [\[4\]][reference-4]

![손이 펜으로 비밀유지 계약서에 서명하려 한다.](images/nda-contract.ko.webp)

<!-- dialogue: rms-contract-condition -->

> 서명해야 쓸 수 있군.

<!-- /dialogue -->

:::

::::


::::panels columns="2"

:::panel rounded="true" style="border-width: 3px;border-color: black;"

그는 독점 소프트웨어 체제에 합류하느냐 마느냐 하는 도덕적 선택의 기로에 서게 된다.

![스톨만이 영화 속 인물들 사이에 서서 서로 다른 길을 선택하는 장면.](images/moral-choice.ko.webp)

<!-- dialogue: proprietary-invitation -->

> Come here!

<!-- /dialogue -->

<!-- dialogue: freedom-refusal -->

> No!

<!-- /dialogue -->

:::

:::panel rounded="true" style="border-width: 3px;border-color: black;"

결국, 스톨만은 그가 오랫동안 경험한 자유 소프트웨어에 대한 신념을 지키고 이를 유지할 수 있는 해커 공동체를 다시 부활시키기 위해 1983년 9월 GNU 프로젝트를 발표했다. 그리고 1984년 1월 MIT를 떠나 개발을 시작했다. [\[4\]][reference-4] [\[10\]][reference-10]

![‘GNU Project’라고 적힌 누 머리 상징 아래에서 스톨만이 단말기 앞에 앉아 새 프로젝트를 생각한다.](images/starting-gnu.webp "size:70%")

:::

::::



이 만화의 대화는 역사 자료를 바탕으로 재구성한 것으로, 실제 발언을 그대로 인용한 것은 아닙니다.

## 참고 자료

1.  리차드 스톨만, [GNU 운영체제와 자유소프트웨어 운동, 오픈소스 혁명의 목소리, 한빛출판사](http://www.hanbit.co.kr/store/books/look.php?p_code=E5329835060), 2013
2.  Sam Williams, [Free as in Freedom](http://www.oreilly.com/openbook/freedom/). 2002
3.  [Incompatible Timesharing System](https://en.wikipedia.org/wiki/Incompatible_Timesharing_System), Wikipedia
4.  Richard Stallman, [The GNU Project](https://www.gnu.org/gnu/thegnuproject.html).
5.  Sam Williams, [For Want of a Printer](https://www.oreilly.com/openbook/freedom/ch01.html), *Free as in Freedom*, 1장, 2002.
6.  Sam Williams, Richard Stallman 개정, [Free as in Freedom 2.0](https://www.fsf.org/faif), 2010 ([PDF](https://static.fsf.org/nosvn/faif-2.0.pdf)).
7.  Donald E. Eastlake, [ITS Status Report](https://dspace.mit.edu/handle/1721.1/6194), MIT AI Memo 238, 1972.
8.  Richard Stallman, [A Serious Bio](https://stallman.org/biographies.html#serious).
9.  Dennis M. Ritchie, [The Evolution of the Unix Time-sharing System](https://minnie.tuhs.org/Mirrors/Dennis/hist.html), 1984 재판.
10. Richard Stallman, [Initial Announcement](https://www.gnu.org/gnu/initial-announcement.html), 1983년 9월 27일.
11. Linus Torvalds, [Notes for Linux release 0.01](https://www.kernel.org/pub/linux/kernel/Historic/old-versions/RELNOTES-0.01), 1991.
12. Linus Torvalds, [Release Notes for Linux v0.12](https://www.kernel.org/pub/linux/kernel/Historic/old-versions/RELNOTES-0.12), 1992.


[reference-3]: https://en.wikipedia.org/wiki/Incompatible_Timesharing_System

[reference-4]: https://www.gnu.org/gnu/thegnuproject.html

[reference-5]: https://www.oreilly.com/openbook/freedom/ch01.html

[reference-6]: https://static.fsf.org/nosvn/faif-2.0.pdf

[reference-8]: https://stallman.org/biographies.html#serious

[reference-9]: https://minnie.tuhs.org/Mirrors/Dennis/hist.html

[reference-10]: https://www.gnu.org/gnu/initial-announcement.html

[reference-11]: https://www.kernel.org/pub/linux/kernel/Historic/old-versions/RELNOTES-0.01

[reference-12]: https://www.kernel.org/pub/linux/kernel/Historic/old-versions/RELNOTES-0.12
