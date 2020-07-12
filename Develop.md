

# 엔트리 구조
- entryjs : 웹 화면 구성 [entryjs github link](https://github.com/entrylabs/entryjs/)
- entry-hw : 하드웨어 모듈 [entry-hw github link](https://github.com/entrylabs/entry-hw/)
- [Entry Docs](https://entrylabs.github.io/docs/guide/entry-hw/2016-05-01-getting_started.html) : 전반적인 초기 엔트리 개발 참조 문서

# entryjs
## 동작 구현 파일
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

- Base class
```javascript
class PingpongBase {
    constructor(cubecnt) {}
    setZero() {}
    sendCommand(packet) {}
    afterReceive(pd) {}
    postCallReturn(script, myfunc) {}
    makePacket(opcode, taskid, opt) {}

    _clampBeats(beats) {}
    _clampTempo(tempo) {}
    _beatsToDuration(beats) {}

    _fillPacketIntoArray(data, opcode, taskid, cubeNo, size) {}
    makeSingleStepPacket(cubeNo, speed, degree) {}
    makeContStepPacket(cubeNo, speed) {}
    makeMusicNotePacket(cebuNo, note, duration) {}
    makeAggregatePacket(opcode, taskid, packets, opt=[]) {}

    _getTileValue(cubeNo, tiltDir) {}
    _isUpperDir(cubeNo, tiltDir) {}
    _getCubeNoFromBlock(script) {}
    _calcSpsFromSpeed(speed_) {}
};
```

- 개별 G2, G3, G4 인스턴스는 PingpongBase 상속받아 구현
- 각 블럭 코드, 언어 문자열만 정의
```javascript
Entry.PingpongG2 = new (class extends PingpongBase {
    constructor(cubecnt) {}
    getBlocks() {}
    setLanguage() {}
})();

module.exports = [Entry.PingpongG2, ... ];
```


## 함수 상세 명세 (G2 기준 설명)

### Base class - 공통적으로 사용하는 함수

- 엔트리 동작 STOP 시 호출되는 초기화함수
```javascript
Entry.PingpongBase.setZero() {
    this.tempo = DEFAULT_TEMPO;

    this.sendCommand(this.makePacket(OPCODE.LEDMATRIX, 0xe3, -1, [0x70, 1, 0, ' ']));
    setTimeout(() => {
        this.sendCommand(this.makePacket(OPCODE.CONTINUOUS_STEPS, 0, -1, [2, 0, 0, 1, 0, 0]));
        setTimeout(() => {
            Entry.hw.sendQueue.COMMAND = {
                id: -1,
            };
            Entry.hw.update();

            this.send_cmd_id = 0;
        }, this.delayTime);
    }, this.delayTime);
}
```

- entry-hw 모듈로 명령 전송
  - 실제 패킷의 내용은 각 block command 안에서 생성됨
```javascript
Entry.PingpongBase.sendCommand(packet) { 
        Entry.hw.sendQueue.COMMAND = { 
            id: ++this.send_cmd_id,
            data: packet,
        };
        Entry.hw.update();
    } 
```
- 엔트로HW 에서 packet 전송 받은 후 이벤트 트리거 위한 검사함수
  - state가 running 상태가 아닐때는 skip
```javascript
Entry.PingpongBase.afterReceive(pd) {
        if (!Entry.engine.isState('run')) {return; }
    
        if (
            this.prev_sensor_data.c0_BUTTON != pd.c0_BUTTON ||
            this.prev_sensor_data.c1_BUTTON != pd.c1_BUTTON ||
            this.prev_sensor_data.c2_BUTTON != pd.c2_BUTTON ||
            this.prev_sensor_data.c3_BUTTON != pd.c3_BUTTON
        ) {
            Entry.engine.fireEvent('pp_when_button_pressed');    // 버튼 눌림 이벤트 트리거
    
            this.prev_sensor_data.c0_BUTTON = pd.c0_BUTTON;
            this.prev_sensor_data.c1_BUTTON = pd.c1_BUTTON;
            this.prev_sensor_data.c2_BUTTON = pd.c2_BUTTON;
            this.prev_sensor_data.c3_BUTTON = pd.c3_BUTTON;
        }
    
        const tiltXc0 = Math.abs(pd.c0_TILT_X) >= this.TILT_THRESHOLD;
        const tiltYc0 = Math.abs(pd.c0_TILT_Y) >= this.TILT_THRESHOLD;
        const tiltXc1 = Math.abs(pd.c1_TILT_X) >= this.TILT_THRESHOLD;
        const tiltYc1 = Math.abs(pd.c1_TILT_Y) >= this.TILT_THRESHOLD;
        const tiltXc2 = Math.abs(pd.c2_TILT_X) >= this.TILT_THRESHOLD;
        const tiltYc2 = Math.abs(pd.c2_TILT_Y) >= this.TILT_THRESHOLD;
        const tiltXc3 = Math.abs(pd.c3_TILT_X) >= this.TILT_THRESHOLD;
        const tiltYc3 = Math.abs(pd.c3_TILT_Y) >= this.TILT_THRESHOLD;

        if (
            tiltXc0 != this.prev_sensor_data.c0_TILT_X ||
            tiltYc0 != this.prev_sensor_data.c0_TILT_Y ||
            tiltXc1 != this.prev_sensor_data.c1_TILT_X ||
            tiltYc1 != this.prev_sensor_data.c1_TILT_Y ||
            tiltXc2 != this.prev_sensor_data.c2_TILT_X ||
            tiltYc2 != this.prev_sensor_data.c2_TILT_Y ||
            tiltXc3 != this.prev_sensor_data.c3_TILT_X ||
            tiltYc3 != this.prev_sensor_data.c3_TILT_Y
        ) {
            Entry.engine.fireEvent('pp_when_tilted');        // 기울기 이벤트 트리거
        }
        this.prev_sensor_data.c0_TILT_X = tiltXc0;     // 중복 트리거 방지를 위한 값저장
        this.prev_sensor_data.c0_TILT_Y = tiltYc0;
        this.prev_sensor_data.c1_TILT_X = tiltXc1;
        this.prev_sensor_data.c1_TILT_Y = tiltYc1;
        this.prev_sensor_data.c2_TILT_X = tiltXc2;
        this.prev_sensor_data.c2_TILT_Y = tiltYc2;
        this.prev_sensor_data.c3_TILT_X = tiltXc3;
        this.prev_sensor_data.c3_TILT_Y = tiltYc3;
    }

```

- 각 블럭 동작 중 일정 시간 대기후 다음 블럭으로 넘어가기 위한 처리 함수
  - 초기 1회 동작 후 delayTime 이내에는 ```return script``` 로 반복
  - 완료 시 ```return script.callReturn()``` 하여 다음 블럭으로 넘어갈 수 있도록 처리
```javascript
Entry.PingpongBase.postCallReturn(script, myfunc) {
        if (myfunc == undefined) {
            return script.callReturn();
        }
    
        if (script.is_start == undefined) {
            script.is_start = true;

            const [packet, waitTime = this.delayTime] = myfunc();

            if (packet && packet.length > 0) {
                this.sendCommand(packet);
            }

            setTimeout(() => {
                script.is_start = false;
            }, waitTime);
            return script;
        } else if (script.is_start == true) {
            return script;
        } else {
            delete script.is_start;

            //Entry.engine.isContinue = false;
            return script.callReturn(); 
        }
    }

```
- 엔트리HW 에 넘기기 위한 PACKET 생성함수
```javascript
Entry.PingpongBase.makePacket(opcode, taskid, cubeNo, opt) {
        // make heder   ( cubeid, cubecnt, op, size, method
        const header = Buffer.from([0xff, 0xff, 0xff, 0xff, 0, 0, opcode, 0, 0]);
        const property = Buffer.from(opt);

        //header.writeUInt16BE(0xFFFF, 0);
        //header.writeUInt16BE(0xFFFF, 2);  // cubdid

        if (cubeNo <= -1) {
            header[3] = 0xff;
        } else {
            header[3] = cubeNo;
        }

        header.writeUInt16BE(taskid, 4);
        header.writeUInt16BE(header.length + property.length, 7);

        return Buffer.concat([header, property]);
    }

```
- 큐브 tilt 값 처리 함수
  - ```afterReceive``` 에서 처리된 값을 이용
```javascript
Entry.PingpongBase._getTiltValue(cubeNo, tiltDir) {
        const pd = Entry.hw.portData;
        let tiltValue = 0;

        if (cubeNo == 0) {
            if (tiltDir == 'F_CIRCLE') {
                tiltValue = pd.c0_TILT_X * -1;
            } else if (tiltDir == 'B_TRIANGLE') {
                tiltValue = pd.c0_TILT_X;
            } else if (tiltDir == 'L_RECTANGLE') {
                tiltValue = pd.c0_TILT_Y * -1;
            } else if (tiltDir == 'R_STAR') {
                tiltValue = pd.c0_TILT_Y;
            }
        } else if (cubeNo == 1) {
            if (tiltDir == 'F_CIRCLE') {
                tiltValue = pd.c1_TILT_X * -1;
            } else if (tiltDir == 'B_TRIANGLE') {
                tiltValue = pd.c1_TILT_X;
            } else if (tiltDir == 'L_RECTANGLE') {
                tiltValue = pd.c1_TILT_Y * -1;
            } else if (tiltDir == 'R_STAR') {
                tiltValue = pd.c1_TILT_Y;
            }
        } else if (cubeNo == 2) {
            if (tiltDir == 'F_CIRCLE') {
                tiltValue = pd.c2_TILT_X * -1;
            } else if (tiltDir == 'B_TRIANGLE') {
                tiltValue = pd.c2_TILT_X;
            } else if (tiltDir == 'L_RECTANGLE') {
                tiltValue = pd.c2_TILT_Y * -1;
            } else if (tiltDir == 'R_STAR') {
                tiltValue = pd.c2_TILT_Y;
            }
        } else if (cubeNo == 3) {
            if (tiltDir == 'F_CIRCLE') {
                tiltValue = pd.c3_TILT_X * -1;
            } else if (tiltDir == 'B_TRIANGLE') {
                tiltValue = pd.c3_TILT_X;
            } else if (tiltDir == 'L_RECTANGLE') {
                tiltValue = pd.c3_TILT_Y * -1;
            } else if (tiltDir == 'R_STAR') {
                tiltValue = pd.c3_TILT_Y;
            }
        }

        return tiltValue;
    }

```

- 엔트리 블럭의 값 처리 예시
  - ```script``` 로 넘겨진 object에서 getNumberValue, getNumberField 등 사용하여 값 획득
```javascript
Entry.PingpongBase._getCubeNoFromBlock(script) {
        let cubeNo = script.getNumberValue('cubeno') - 1;
        if (cubeNo < 0) {
            cubeNo = 0;
        }
        if (cubeNo >= this.cubeCnt) {
            cubeNo = this.cubeCnt - 1;
        }
        return cubeNo;
    }

```


### G2 instance 구현 

- 생성자
  - ```this.blockMenuBlocks``` : 해당 인스턴스(class) 사용시 표시 될 블럭리스트 정의
```javascript
Entry.PingpongG2.constructor() {
        super(2);
        this.id = '35.2';
        this.name = 'PingpongG2';
        this.url = 'https://www.roborisen.com';
        this.imageName = 'pingpong_g2.png';
        this.title = {
            ko: '핑퐁 G2',
            en: 'Pingpong G2',
        };
        this.blockMenuBlocks = [        // 실제 사용될 블럭들의 리스트
            'pingpong_g2_when_button_pressed',
            'pingpong_g2_when_tilted',
            'pingpong_g2_is_button_pressed',
            'pingpong_g2_is_tilted',
            'pingpong_g2_get_tilt_value',
            'pingpong_g2_is_top_shape',
            'pingpong_g2_get_sensor_value',
            'pingpong_g2_multi_motor_rotate',
            'pingpong_g2_motor_rotate',
            'pingpong_g2_start_multi_motor_rotate',
            'pingpong_g2_start_motor_rotate',
            'pingpong_g2_stop_motor_rotate',
            'pingpong_g2_rotate_servo_mortor',
            'pingpong_g2_set_dot_pixel',
            'pingpong_g2_set_dot_string',
            'pingpong_g2_set_dot_clear',
            'pingpong_g2_playNoteForBeats',
            'pingpong_g2_playChordForBeats',
            'pingpong_g2_restForBeats',
            'pingpong_g2_setTempo',
            'pingpong_g2_getTempo',
        ];
    }       
```

- ```getBlocks()``` : 실제 블럭들의 동작 코딩 구현
```javascript
Entry.PingpongG2.getBlocks() {
        return {

        pingpong_g2_when_button_pressed: {
            color: EntryStatic.colorSet.block.default.HARDWARE,
            outerLine: EntryStatic.colorSet.block.darken.HARDWARE,
            skeleton: 'basic_event',
            statements: [],
            params: [
            {
                type: 'Indicator',
                img: 'block_icon/start_icon_hardware.svg',
                size: 14,
                position: { x: 0, y: -2 },
            },
            {
                type: 'Dropdown',
                options: Lang.Blocks.pingpong_g2_cube_id,
                value: 0,
                fontSize: 11,
                bgColor: EntryStatic.colorSet.block.darken.HARDWARE,
                arrowColor: EntryStatic.colorSet.arrow.default.HARDWARE,
            },
            ],
            events: {},
            def: {
                params: [],
                type: 'pingpong_g2_when_button_pressed',
            },
            paramsKeyMap: {
                CUBEID: 1,
            },
            class: 'PingpongG2',
            isNotFor: ['PingpongG2'],
            event: 'pp_when_button_pressed',
            func(sprite, script) {
                const cubeId = script.getNumberField('CUBEID');
                const pd = Entry.hw.portData;

                if ((cubeId == 0 && pd.c0_BUTTON == 1) || (cubeId == 1 && pd.c1_BUTTON == 1)) {
                    return script.callReturn();
                }
                return this.die(); 
            },
        },

        pingpong_g2_when_tilted: {},

        pingpong_g2_is_button_pressed: {
            color: EntryStatic.colorSet.block.default.HARDWARE,
            outerLine: EntryStatic.colorSet.block.darken.HARDWARE,
            skeleton: 'basic_boolean_field',
            statements: [],
            params: [
            {
                type: 'Dropdown',
                options: Lang.Blocks.pingpong_g2_cube_id,
                value: 0,
                fontSize: 11,
                bgColor: EntryStatic.colorSet.block.darken.HARDWARE,
                arrowColor: EntryStatic.colorSet.arrow.default.HARDWARE,
            },
            ],
            def: {
                params: [null],
                type: 'pingpong_g2_is_button_pressed',
            },
            paramsKeyMap: {
                CUBEID: 0,
            },
            class: 'PingpongG2',
            isNotFor: ['PingpongG2'],
            func(sprite, script) {
                const cubeId = script.getNumberField('CUBEID');
                const pd = Entry.hw.portData;

                return (cubeId == 0 && pd.c0_BUTTON == 1) || (cubeId == 1 && pd.c1_BUTTON == 1);
            },
        },
        pingpong_g2_is_tilted: {},
        pingpong_g2_get_tilt_value: {},
        pingpong_g2_get_sensor_value: {},
        pingpong_g2_is_top_shape: {},
        pingpong_g2_multi_motor_rotate: {},
        pingpong_g2_motor_rotate: {},
        pingpong_g2_start_multi_motor_rotate: {},
        pingpong_g2_start_motor_rotate: {},
        pingpong_g2_stop_motor_rotate: {},
        pingpong_g2_rotate_servo_mortor: {},
        pingpong_g2_set_dot_pixel: {},
        pingpong_g2_set_dot_string: {},
        pingpong_g2_set_dot_clear: {},
        pingpong_g2_playNoteForBeats: {},
        pingpong_g2_playChordForBeats: {},
        pingpong_g2_restForBeats: {},
        pingpong_g2_setTempo: {},
        pingpong_g2_getTempo: {},

        };
    }
```

- get_sensor_value : ```값``` 블럭
```javascript
Entry.PingpongG2.getBlocks() = return {

        pingpong_g2_get_sensor_value: {
             color: EntryStatic.colorSet.block.default.HARDWARE,
             outerLine: EntryStatic.colorSet.block.darken.HARDWARE,
             skeleton: 'basic_string_field',
             params: [
             {
                type: 'Dropdown',
                options: Lang.Blocks.pingpong_g2_cube_id,
                value: 0,
                fontSize: 11, 
                bgColor: EntryStatic.colorSet.block.darken.HARDWARE,
                arrowColor: EntryStatic.colorSet.arrow.default.HARDWARE,
            },
            {
                type: 'Dropdown',
                options: [
                [Lang.Blocks.pingpong_sensor_proximity, 'PROXIMITY'],
                [Lang.Blocks.pingpong_sensor_ain, 'AIN'],
                ],
                value: 'PROXIMITY',
                fontSize: 11,
                bgColor: EntryStatic.colorSet.block.darken.HARDWARE,
                arrowColor: EntryStatic.colorSet.arrow.default.HARDWARE,
            },
            ],
            def: { params: [], type: 'pingpong_g2_get_sensor_value' },
            paramsKeyMap: { CUBEID: 0, SENSOR: 1 },
            class: 'PingpongG2',
            isNotFor: ['PingpongG2'],
            func(sprite, script) {
                const cubeId = script.getNumberField('CUBEID');
                const sensorType = script.getStringField('SENSOR', script);
                const pd = Entry.hw.portData;
                let value = 0;

                if (sensorType == 'PROXIMITY') {
                    if (cubeId == 0) {
                        value = pd.c0_PROXIMITY;
                    } else if (cubeId == 1) {
                        value = pd.c1_PROXIMITY;
                    }
                } else if (sensorType == 'AIN') {
                    if (cubeId == 0) {
                        value = pd.c0_AIN;
                    } else if (cubeId == 1) {
                        value = pd.c1_AIN;
                    }
                }

                return value;
            },
        },
```

- playChordForBeats : ```동작``` 블럭
```javascript
Entry.PingpongG2.getBlocks() = return {

        pingpong_g2_playChordForBeats: {
            color: EntryStatic.colorSet.block.default.HARDWARE,     // HW블럭 색상은 엔트리 고정값 사용
            outerLine: EntryStatic.colorSet.block.darken.HARDWARE,  // 엔트리 고정값
            skeleton: 'basic',      // 블럭 모양
            statements: [],
            params: [               // 파라메터 리스트. Dropdown. Block 등
                {
                    type: 'Dropdown',
                    options: Lang.Blocks.pingpong_g2_cube_id,
                    value: 0,
                    fontSize: 11,
                    bgColor: EntryStatic.colorSet.block.darken.HARDWARE,
                    arrowColor: EntryStatic.colorSet.arrow.default.HARDWARE,
                },
                {
                    type: 'Dropdown',
                    options: Lang.Blocks.pingpong_opts_music_notes,
                    value: 48,
                    fontSize: 11,
                    bgColor: EntryStatic.colorSet.block.darken.HARDWARE,
                    arrowColor: EntryStatic.colorSet.arrow.default.HARDWARE,
                },
                {
                    type: 'Dropdown',
                    options: Lang.Blocks.pingpong_g2_cube_id,
                    value: 1,
                    fontSize: 11,
                    bgColor: EntryStatic.colorSet.block.darken.HARDWARE,
                    arrowColor: EntryStatic.colorSet.arrow.default.HARDWARE,
                },
                {
                    type: 'Dropdown',
                    options: Lang.Blocks.pingpong_opts_music_notes,
                    value: 48,
                    fontSize: 11,
                    bgColor: EntryStatic.colorSet.block.darken.HARDWARE,
                    arrowColor: EntryStatic.colorSet.arrow.default.HARDWARE,
                },
                { type: 'Block', accept: 'string', defaultType: 'number', value: '1' },
                {
                    type: 'Indicator',
                    img: 'block_icon/hardware_icon.svg',
                    size: 12,
                },
            ],
            events: {},
            def: { params: [], type: 'pingpong_g2_playChordForBeats' },
            paramsKeyMap: {
                CUBEID_1: 0,
                NOTE_1: 1,
                CUBEID_2: 2,
                NOTE_2: 3,
                BEATS: 4,
            },
            class: 'PingpongG2_Music',
            isNotFor: ['PingpongG2'],
            func(sprite, script) {
                return Entry.PingpongG2.postCallReturn(script, () => {
                    const cubeId1 = script.getNumberField('CUBEID_1');
                    const cubeId2 = script.getNumberField('CUBEID_2');
                    const NOTE1 = script.getNumberField('NOTE_1', script);
                    const NOTE2 = script.getNumberField('NOTE_2', script);

                    const BEATS = script.getNumberValue('BEATS', script);
                    const cBeats = Entry.PingpongG2._clampBeats(BEATS);
                    const durationSec = Entry.PingpongG2._beatsToDuration(cBeats);

                    const waitTime = durationSec * 10 + 30;

                    const arr1 = Entry.PingpongG2.makeMusicNotePacket(
                        cubeId1,
                        NOTE1,
                        durationSec
                    );
                    const arr2 = Entry.PingpongG2.makeMusicNotePacket(
                        cubeId2,
                        NOTE2,
                        durationSec
                    );

                    const packet = Entry.PingpongG2.makeAggregatePacket(
                        OPCODE.MUSIC,
                        0xa2,
                        [arr1, arr2],
                        [0, 0]
                    );

                    return [packet, waitTime];
                });
            },
        },
```

- setLanguage() : 다국어 처리 위한 부분
  - 각 블럭 이름에 맞춰 언어 설정
```javascript
    Entry.PingpongG2.setLanguage() {
        return {
            ko: {
                template: {
                    pingpong_g2_when_button_pressed: '%1 %2 큐브 버튼을 눌렀을 때',
                    pingpong_g2_when_tilted: '%1 %2 큐브를 %3로 기울였을 때',
                    pingpong_g2_is_button_pressed: '%1 큐브 버튼이 눌렸는가?',
                    pingpong_g2_is_tilted: '%1 큐브가 %2로 기울어졌는가?',
                    pingpong_g2_is_top_shape: '%1 큐브의 윗면에 %2 모양이 있는가?',
                    pingpong_g2_get_tilt_value: '%1 큐브의 %2 방향 기울기',
                    pingpong_g2_get_sensor_value: '%1 큐브의 %2 센서값',
                    pingpong_g2_multi_motor_rotate:
                        '모터1을 %1 방향 %2 도, 모터2를 %3 방향 %4 도 회전하기 %5',
                    pingpong_g2_motor_rotate: '%1 모터를 %2 방향으로 %3 도 회전하기 %4',
                    pingpong_g2_start_multi_motor_rotate:
                        '모터1 속도를 %1, 모터2 속도를 %2으로 계속 회전하기 %3',
                    pingpong_g2_start_motor_rotate: '%1 모터의 속도를 %2으로 계속 회전하기 %3',
                    pingpong_g2_stop_motor_rotate: '%1 모터 멈추기 %2',
                    pingpong_g2_set_dot_pixel: '%1 번째 큐브의 도트 X:%2 Y:%3 %4 %5',
                    pingpong_g2_set_dot_string:
                        '%1 번째 큐브에 도트 문자열 %2 %3초동안 보여주기 %4',
                    pingpong_g2_set_dot_clear: '%1 번째 큐브의 화면 지우기 %2',
                    pingpong_g2_rotate_servo_mortor: '%1 번째 큐브의 서보모터 %2도로 설정하기 %3',
                    pingpong_g2_playNoteForBeats: '%1 큐브의 %2 음을 %3 박자로 연주하기 %4',
                    pingpong_g2_playChordForBeats: '%1 큐브 %2, %3 큐브 %4, %5 박자로 연주하기 %6',
                    pingpong_g2_restForBeats: '%1 박자 쉬기 %2',
                    pingpong_g2_setTempo: '악보 빠르기를 %1 으로 정하기 %2',
                    pingpong_g2_getTempo: '악보 빠르기',
                },
                Blocks: {
                    ...this.lang_defblock.ko,

                    pingpong_g2_cube_id: [
                        ['1번', 0],
                        ['2번', 1],
                    ],
                    pingpong_g2_cube_all: [
                        ['1번', 0],
                        ['2번', 1],
                        ['모든', -1],
                    ],
                },
            },
            en: {
                template: {
                    pingpong_g2_when_button_pressed: '%1 %2 cube button pressed',
                    pingpong_g2_when_tilted: '%1 %2 cube tilted to %3',
                    pingpong_g2_is_button_pressed: '%1 cube button pressed?',
                    pingpong_g2_is_tilted: '%1 cube tilted to %2',
                    pingpong_g2_is_top_shape: '%1 cube shown %2 in top view?',
                    pingpong_g2_get_tilt_value: '%1 cube tilt angle to %2',
                    pingpong_g2_get_sensor_value: '%1 cube read sensor %2',
                    pingpong_g2_multi_motor_rotate:
                        'rotate motor1 %2 degrees %1, motor2 %4 degrees %3 %5',
                    pingpong_g2_motor_rotate: 'rotate %2 degrees %1 %3',
                    pingpong_g2_start_multi_motor_rotate:
                        'set motor1 speed to %1, motor2 speed to %2 %3',
                    pingpong_g2_start_motor_rotate: 'set motor speed to %1 %2',
                    pingpong_g2_stop_motor_rotate: 'stop motor rotate %1',
                    pingpong_g2_rotate_servo_mortor: 'set servo mortor to %1 degrees %2',
                    pingpong_g2_set_dot_pixel: '%1 cube set DOT X:%2 Y:%3 %4 %5',
                    pingpong_g2_set_dot_string:
                        'print %1 cube string %2 during %3 seconds to DOT %4',
                    pingpong_g2_set_dot_clear: '%1 cube clear DOT %2',
                    pingpong_g2_playNoteForBeats: '%1 cube play note %2 for %3 beats %4',
                    pingpong_g2_playChordForBeats: '%1 cube %2, %3 cube %4 for %5 beats %6',
                    pingpong_g2_restForBeats: 'rest for %1 beats %2',
                    pingpong_g2_setTempo: 'set tempo to %1 %2',
                    pingpong_g2_getTempo: 'tempo',
                },
                Blocks: {
                    // 생략
                },
            },
        };

```





# entry-hw

## 동작 구현 파일
> file path: app/modules/

- 실제 동작 코드는 js 파일로 기본적으로 ```app/modules/baseModule``` 상속 받아 구현
- description으로 json 파일 사용
- HW 선택 화면에 사용할 image 

### pingpong_g1.js

- 기본 구조 (자세한 내용은 multi 참조)
```javascript
const BaseModule = require('./baseModule');
class PingpongG1 extends BaseModule { 
    constructor() {}

    makePackets(method, grpid = 0) {}

    // 초기 설정
    init(handler, config) {}

    eventController(state) {}

    // 연결 후 초기에 송신할 데이터가 필요한 경우 사용합니다.
    requestInitialData(sp, payload) {}

    // 연결 후 초기에 수신받아서 정상연결인지를 확인해야하는 경우 사용합니다.
    checkInitialData(data, config) {}

    // optional. 하드웨어에서 받은 데이터의 검증이 필요한 경우 사용합니다.
    validateLocalData(data) {}

    // 엔트리에서 받은 데이터에 대한 처리
    handleRemoteData(handler) {}

    // 하드웨어 기기에 전달할 데이터
    requestLocalData() {}

    // 하드웨어에서 온 데이터 처리
    handleLocalData(data) {}

    // 엔트리로 전달할 데이터
    requestRemoteData(handler) {}


    connect() {}

    // 하드웨어 연결 해제 시 호출됩니다.
    disconnect(connect) {}

    // 엔트리와의 연결 종료 후 처리 코드입니다.
    reset() {}
}

```

### pingpong_g1.json

```json
{
    "id": "350101",
    "name": {
        "en": "Pingpong G1",
        "ko": "핑퐁 G1"
    },
    "category": "robot",
    "platform": ["win32", "darwin"],
    "icon": "pingpong_g1.png",
    "module": "pingpong_g1.js",
    "url": "https://www.roborisen.com",
    "driver": [
        {
            "win32-ia32": "CP210x_VCP_Windows/CP210xVCPInstaller_x86.exe",
            "win32-x64": "CP210x_VCP_Windows/CP210xVCPInstaller_x64.exe",
            "darwin-x64": "Mac_OSX_VCP_Driver/SiLabsUSBDriverDisk.dmg",
            "translate": "블루투스 드라이버 (필요한 경우)"
        }
    ],
    "reconnect": true,
    "selectPort": true,
    "handshake": {
        "type": "digit",
        "message": {
            "default": "연결할 그룹 번호를 입력해 주세요. (지정된 그룹 번호가 없다면 '00' 으로 입력해 주세요)"
        }
    },
    "hardware": {
        "type": "bluetooth",
        "control": "slave",
        "duration": 10000,
        "vendor": "Microsoft",
        "lostTimer": 5000,
        "firmwarecheck": false,
        "baudRate": 115200
    }
}
```


## 함수 상세 명세 (G2 기준 설명)

### 멀티 큐브 base class : pingpong_base.js

- 기본 생성자
- 각 상속 구현된 G2,G3,G4 인스턴스에서 큐브의 갯수 전달 받아 저장
```javascript
    PingpongBase.constructor(cubeCnt) {
        super();
    
        this.readValue = {};
        this.send_cmd = {};
        this.cmd_seq = 0;
    
        this.sp = null;
        this.isCubeConnecting = false;
        this.isCheckConnecting = false;
        this.isConnected = false;
        this.useNotification = false;

        this.cubeCount = cubeCnt || 2;
        this.checkBuffer = null;
    
        console.log('PINGPONG construct : G%d', this.cubeCount);
    }
```

- 기본 동작을 위한 패킷 생성 함수
- connect, disconnect, setMultirole, getSeosorData 만 사용
```javascript
    PingpongBase.makePackets(method, grpid = 0) {
        // CUBE_ID[0:3] / ASSIGNED_ID[4:5] / OPCODE[6] / SIZE[7:8] / OPT[9..11]
        // virtual
    
        let result = null;
        if (method === 'connect') {
            result = Buffer.from([0xdd, 0xdd, grpid, 0x00, 0x00, 0x00, 0xda, 0x00, 0x0b, 0x00, 0x00]);
            //result[2] = this.groupId;
        } else if (method === 'disconnect') {
            result = Buffer.from([0xff, 0xff, 0xff, 0xff, 0x00, 0x00, 0xa8, 0x00, 0x0a, 0x01]);
            //result = Buffer.from('ffffffff0000a8000a01', 'hex');
        } else if (method === 'checkdongle') {
            result = Buffer.from([0xdd, 0xdd, 0xdd, 0xdd, 0x00, 0x01, 0xda, 0x00, 0x0b, 0x00, 0x0d]);
        } else if (method === 'setMultirole') {
            result = Buffer.from([0xff, 0xff, 0x00, 0xff, this.cubeCount << 4, 0x00, 0xad, 0x00, 0x0b, 0x0a, 0x00]);
            if (grpid > 0) {
                result[2] = grpid;
                result[9] = 0x1a;
                result[10] = grpid;
            }
        } else if (method === 'getSensorData') {
            result = Buffer.from([
                0xff,
                0xff,
                0xff,
                0xff, // position
                0x00,
                0xc8, // continuous sampling
                0xb8,
                0x00,
                0x0b,
                30, // interval
                0x01,
            ]);
        }

```

- 연결 후 초기에 송신할 데이터가 필요한 경우 사용합니다.
```javascript
    PingpongBase.requestInitialData(sp, payload) {
        let grpid = payload.match(/[0-7]{1,2}$/g);
        if (grpid == null) {
            console.warn('Wrong group id inputted', payload);
            return null;
        }
        let grpno = parseInt(grpid[0], 16);
        return this.makePackets('setMultirole', grpno);
    }

```

- 연결 후 초기에 수신받아서 정상연결인지를 확인해야하는 경우 사용합니다.
  - G1에서는 응답오면 연결 상태로 보지만, multiRole 접속 시 모든 큐브가 다 연결되었는지 확인을 위한 부분 존재 (isPingpongConneected)
```javascript
    PingpongBase.checkInitialData(data, config) {
        if (this.checkBuffer) {
            this.checkBuffer = Buffer.concat([this.checkBuffer, data]);
        } else {
            this.checkBuffer = Buffer.from(data);
        }

        let payload = this.checkBuffer;
    
        if (payload.length >= 9) {
            const packetSize = payload.readInt16BE(7);
            if (payload.length >= packetSize) {
                const packet = payload.slice(0, packetSize);
                console.log('PACKET: ', packetSize);

                if (this.isPingpongConnected(packet) == true) {
                    console.info('checkInitialData(): all cube connected!');
                    return true;
                }

                // skip this packet
                this.checkBuffer = Buffer.from(payload.slice(packetSize));
                console.log('After skip: ', this.checkBuffer);
                return;
            }
        }
    }

```

- 엔트리에서 받은 데이터에 대한 처리
- ```COMMAND``` 로 전달 받은 packet을 시리얼로 전송하는 함수
```javascript
    PingpongBase.handleRemoteData(handler) {
        this.send_cmd = handler.read('COMMAND');
        if (this.send_cmd) {
            if (this.send_cmd.id > this.cmd_seq) {
                this.cmd_seq = this.send_cmd.id;
                const sendBuffer = Buffer.from(this.send_cmd.data);
                this.sp.write(sendBuffer);
            } else if (this.send_cmd.id == -1) {        // 엔트리에서 동작 정지 등 했을때 초기화를 위한 magic code
                this.cmd_seq = 0;
            }
        }
    }

```

- 하드웨어로부터  받은 데이터를 처리
  - 핑퐁에서는 센서 값을 파싱하여 구조체에 저장
```javascript
    PingpongBase.handleLocalData(data) {
        if (!this.isConnected) {
        }

        if (data.length >= 9) {
            const packetSize = data.readInt16BE(7);
            const opcode = data[6];
    
            if (data.length >= packetSize && packetSize >= 19) {
                if (opcode == 0xb8 && data[5] == 0xc8) {
                    const cubeid = data[3];
                    if (cubeid >= this.cubeCount) {
                        return;
                    }
                    const sensor = this._sensorData[cubeid];

                    sensor.MOVE_X = data.readInt8(12);
                    sensor.MOVE_Y = data.readInt8(13);
                    sensor.MOVE_Z = data.readInt8(14);

                    const xx = Math.max(Math.min(data.readInt8(15), 90), -90);
                    let yy = Math.max(Math.min(data.readInt8(16), 90), -90);
                    yy *= -1;
                    const zz = Math.max(Math.min(data.readInt8(17), 90), -90);
                    sensor.TILT_X = xx;
                    sensor.TILT_Y = yy;
                    sensor.TILT_Z = zz;

                    sensor.BUTTON = data[11];

                    sensor.PROXIMITY = data.readUInt8(18);

                    // 기존 FW 70 버전 = data length 19 bytes (ANALOG IN 미지원)
                    if (packetSize > 19) {
                        sensor.AIN = data.readUInt8(19) * 4;
                    } else {
                        sensor.AIN = 0;
                    }

                    //XXX: sensor data 묶어서 보낼 경우 사용
                    //this.readValue.SENSOR = sensor;

                }
            } else {
                //TODO: 기타 응답 패킷 처리 필요부분 추가
                //console.log('P:Board Data: %s ', this.dbgHexstr(data));
            }
        }
    }

```

- HW모듈에서 엔트리로 전달할 데이터를 처리
- 센서 데이터 파싱한 결과를 전달
```javascript
    PingpongBase.requestRemoteData(handler) {
        const self = this;
        Object.keys(this.readValue).forEach((key) => {
            if (self.readValue[key] !== undefined) {
                handler.write(key, self.readValue[key]);
            }
        });

        //XXX: entryjs의 monitorTemplate 사용하려면 트리상단에 PORT 정보 보내야함
        for (let cubeid = 0; cubeid < this.cubeCount; cubeid++) {
            const sdata = this._sensorData[cubeid];
            Object.keys(sdata).forEach((key) => {
                if (sdata[key] !== undefined) {
                    //console.log(" --handler.write (%s) = %j ", key, self._sensorData[key]);
                    handler.write(`c${cubeid.toString()}_${key}`, sdata[key]);
                }
            });
        }
    }
```


- 하드웨어 연결 해제 시 호출됩니다.
  - USB Dongle(시리얼)에 'Disconnect' packet 전송하고 종료
```javascript
    PingpongBase.disconnect(connect) {
        if (this.sp) {
            // set led
            //this.sp.write( Buffer.from('ffffffff0000ce000e0200000150', 'hex') );
            // getSensor disable
            //this.sp.write( Buffer.from('ffffffff00c8b8000b0001', 'hex') );

            this.sp.write(this.makePackets('disconnect'), (err) => {
                if (this.sp.isOpen) {
                    console.log('Disconnect');
                    connect.close();
                }
                this.sp = null;
            });
        } else {
            connect.close();
        }
    }

```


### 개별 큐브 모드 (G2, G3, G4) 인스턴스 구현 파일

- pingpong_g2.js
  - 개별 큐브 구현파일에서는 센서값 저장 구조체, 큐브 연결 검사 함수만 구현하여 사용 

```javascript
const PingpongBase = require('./pingpong_base');
    
class PingpongG2 extends PingpongBase {
    constructor() {
        super(2);
        this._sensorData = [    // 개별 큐브의 센서값 파싱 저장용 
            {
                MOVE_X: 0,
                MOVE_Y: 0,
                MOVE_Z: 0,
                TILT_X: 0,
                TILT_Y: 0,
                TILT_Z: 0,
                BUTTON: 0,
                PROXIMITY: 0,
                AIN: 1,
            },
            {
                MOVE_X: 0,
                MOVE_Y: 0,
                MOVE_Z: 0,
                TILT_X: 0,
                TILT_Y: 0,
                TILT_Z: 0,
                BUTTON: 0,
                PROXIMITY: 0,
                AIN: 0,
            },
        ];
    }

    isPingpongConnected(packet) {       // 큐브 연결 시 multiRole 응답 확인 후에만 다음단계로 진행
        console.log('check packet: ', packet[6].toString(16), packet);

        if (packet.length >= 18) {
            const opcode = packet[6];
            if (opcode == 0xad || opcode == 0xae) {
                if (packet[11] == 0x01) {
                    return true;
                }
            }
        }
        return false;
    }
}

module.exports = new PingpongG2();

```


