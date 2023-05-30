# discord_git 코드 설명
## 실행방법
translate.js 파일이 주 실행파일입니다

node.js 설치 후 .env파일을 만들어주어야 합니다.

이후 node translate 를 적어 실행시킬 수 있습니다.

### .env파일 내용
TOKEN = 디스코드 봇 토큰

client_id = 파파고 봇 토큰

client_secret = 파파고 봇 시크릿토큰

discord_client_id = 디스코드 봇 애플리케이션 id

guildid = 서버 id

## root의 주요파일들
### deploy-commands.js
슬래쉬 커맨드를 디스코드 서버에 등록하는 파일입니다.

해당 파일을 실행하지 않으면 수정한 슬래쉬커맨드 내역이 등록되지 않습니다.

root에서 node deploy-commands 를 통해 실행시킬 수 있습니다.

## events의 파일들
### DateCheck
디스코드 봇을 실행하고 있는 컴퓨터의 시간을 찍습니다.

테스트파일입니다.

### [[embedD]]
봇의 프로필을 띄웁니다.

const { EmbedBuilder } = require('discord.js'); 를 통해 엠베드 빌더를 선언해야합니다.

setTitle은 제일 상단의 제목입니다.

setURL은 제목을 누를 시 해당 URL로 이동합니다.

setColor는 왼쪽에 나타나는 긴 선의 색으로 0x색코드를 사용합니다

setDescription는 제목 바로 아래에 나타나는 스트링입니다.

setThumbnail은 옆에 뜨는 사진으로 사진의 URL을 적습니다.

addFields를 통해 추가 설명을 추가할 수 있습니다.

discord.js 14버전 기준으로  message.channel.send({ embeds: [embed] });를 통해 출력합니다.

### ready
디스코드 봇 실행시 콘솔에 실행되었음을 표시합니다. db의 파일도 초기화시킵니다.

console.log를 통해 콘솔에 표시합니다.

### Slashcall
commands 디렉토리에 들어있는 슬래쉬 명령어를 실행시키기 위한 주요 명령어입니다.

### translateevent
주요 번역 파일입니다.

axios를 통해 파파고의 api로 요청을 전송하여 번역된 말을 받아옵니다.

axios를 통해 보내는 패킷은 반드시 URL , paramiter, header로 구성되어야 합니다.

!papa로도 실행시킬 수 있습니다.

### translatealways
더미 파일입니다.

채널연동번역을 위해 상시번역을 테스트하려고 만든 파일입니다.


## commands의 파일들
### Builder
사용자로부터 번역할 언어의 종류를 받습니다.

원어와 번역어를 받아야 하며 2개 모두 필수 인수입니다.

2개의 입력을 db파일과 연결하여 저장합니다. 일종의 전역변수 입니다.

### butten
버튼을 눌러 원하는 번역사이트의 URL을 출력합니다.

### setchannel
더미 파일입니다.

채널을 지정하여 2개의 채널이 서로 연동되게 하는 것이 목적입니다.

###tempset
상시번역 on/off 기능을 위해 임시적으로 구현한 파일입니다.

## 패키지
discord.js 자바스크립트 개발을 위한 주요패키지입니다. 오픈소스입니다

axios 오픈소스에서 요청을 위해 사용했습니다.

deepl-node deepl api사용을 위해 있습니다. 사용되지 않습니다.

dotenv .env파일을 이용한 환경변수 사용에 사용됩니다.

express 파파고api 테스트를 위해 사용되었습니다. 현재 사용되지 않습니다.

papago 파파고api 테스트를 위해 사용되었습니다. 사용되지 않습니다.

qs 오픈소스에서 params 파일을 묶기 위해 사용했습니다.
