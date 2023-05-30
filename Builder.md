## 기본인자
data: new SlashCommandBuilder() 를 통해 슬래쉬커맨드 임을 선언합니다.
setName() 명령어의 이름을 정합니다. /명령어이름으로 호출되게됩니다.
setDescription() 해당 명령어의 설명을 추가합니다. 명령어가 표시될 때 설명 또한 함께 표시됩니다.
.addStringOption(option => 문자열을 받는 인수를 추가합니다.
                           종류에는 Integer, Boolean, Number 등 형태가 존재 합니다.

## option 인자
setName 인자의 이름입니다. 어떤 인자인지 식별하게 해줍니다
setDescription 해당 인자를 적을 때 어떤 인자인지 설명을 띄워줍니다.
setRequired 해당 인자를 공백으로 할 수 없게 합니다.
addChoices 선택지를 제공합니다. 선택지 이외의 답을 제시할 수 없도록 만듭니다.
{ name: '한국어', value: 'ko' } name은 선택지의 이름이며 value은 선택지의 실질적인 값입니다.

## 사용법
설정되어진 인자는 interaction.options.getString('인자이름'); 등을 통해 가져올 수 있습니다.


