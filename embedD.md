const { EmbedBuilder } = require('discord.js'); 를 통해 엠베드 빌더를 선언해야합니다.

setTitle은 제일 상단의 제목입니다.

setURL은 제목을 누를 시 해당 URL로 이동합니다.

setColor는 왼쪽에 나타나는 긴 선의 색으로 0x색코드를 사용합니다

setDescription는 제목 바로 아래에 나타나는 스트링입니다.

setThumbnail은 옆에 뜨는 사진으로 사진의 URL을 적습니다.

addFields를 통해 추가 설명을 추가할 수 있습니다.

discord.js 14버전 기준으로  message.channel.send({ embeds: [embed] });를 통해 출력합니다.