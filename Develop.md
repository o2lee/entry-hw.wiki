
---

## 엔트리 구조
- entryjs : 웹 화면 구성 [entryjs github link](https://github.com/entrylabs/entryjs/README.md)
- - 
- entry-hw : 하드웨어 모듈 [entry-hw github link](https://github.com/entrylabs/entry-hw/README.md)

## entryjs

개별 hardware 블럭 구현 모듈들은 다음 위치에서 작성
> file path: src/playground/blocks/hardware/



### block_pingpong.js

- Pingpong G1 구현 파일
전체 class 구성은 다음과 같은 형태이며, 모듈 exports 

```javascript
Entry.PingpongG1 = new (class PingpongG1 {
    constructor() {}
    setZero() {}
    sendCommand(packet) {}
    afterReceive(pd) {}
    postCallReturn(script, myfunc) {}
    makePacket(opcode, taskid, opt) {}

    _clampBeats(beats) {}
    _clampTempo(tempo) {}
    _beatsToDuration(beats) {}

    getBlocks() {}
    setLanguage() {}
})();

module.exports = Entry.PingpongG1;
```





### block_pingpong_multi.js

- Pingpong G2~G4 까지 멀티 큐브 구현 파일

```javascript
Entry.PingpongG1 = new (class PingpongG1 {
    constructor() {}
    setZero() {}
    sendCommand(packet) {}
    afterReceive(pd) {}
    postCallReturn(script, myfunc) {}
    makePacket(opcode, taskid, opt) {}

    _clampBeats(beats) {}
    _clampTempo(tempo) {}
    _beatsToDuration(beats) {}

    getBlocks() {}
    setLanguage() {}
})();

module.exports = Entry.PingpongG1;
```

## entry-hw

> file path: app/modules/

### pingpong_g1.js
### pingpong_base.js
### pingpong_g2.js, pingpong_g3.js, pingpong_g4.js
### 동일 디렉토리의 json



윈도우의 경우, 관리자 권한 명령 프롬프트에서
```bash
npm install --global --production windows-build-tools
```
로 한번에 설치할 수 있습니다. [Windows-Build-Tools](https://github.com/felixrieseberg/windows-build-tools) 를 참고해 주세요.

```bash
npm install --global node-gyp
```

## CommandLine arguments

프로그램 실행시 인자를 추가하는 것으로 프로그램 설정을 변경할 수 있습니다.

- --debug (-d, default = false): 프로그램 실행시 개발자콘솔(devtool) 이 같이 오픈됩니다.
- --config (-c, default = 'entry'): config 파일 명칭을 선택합니다. 위치는 \<projectPath\>/config/config.${name}.json 입니다.
- --lang (-l): locale 을 설정할 수 있습니다. 기본적으로 ko, en, jp 를 지원합니다. 코드 기여를 통해 타 다국어를 지원하게 만들 수 있습니다.
  - lang 은 기본적으로 OS 의 locale 값을 따릅니다. 
## Entry Hardware Full Documentation

[Entry Docs](https://entrylabs.github.io/docs/guide/entry-hw/2016-05-01-getting_started.html)

## Copyright and License

[The MIT License (MIT)](https://github.com/entrylabs/entry-hw/blob/master/LICENSE)
