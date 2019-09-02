[Model]
```css
namespace S1SVMSSDKv2.Model.Alarm
{
    public class SVMSEventInformation
    {
        public string DeviceGUID { get; set; }
        public int DeviceType { get; set; }
        public string DeviceName { get; set; }

        public AlarmInformation AlarmProperty { get; set; }
        public List<DeviceCameraRecordInformation> DeviceCameraRecordInformationList { get; set; }

        public SVMSEventInformation()
        {
            this.AlarmProperty = new AlarmInformation();
            this.DeviceCameraRecordInformationList = new List<DeviceCameraRecordInformation>();
        }
    }

    public class AlarmInformation
    {
        public int DeviceGroupType { get; set; }
        public int Type { get; set; }
        public long Time { get; set; }
        public string Description { get; set; }
        public string RegionInformation { get; set; }
        public string ExtraMainInformation { get; set; }
        public string ExtraSubInformation { get; set; }

        public long RecordDurationTime { get; set; }
    }

    public class DeviceCameraRecordInformation
    {
        public string RecordFilePath { get; set; }

        public long PreRecordTime { get; set; }
        public long PostRecordTime { get; set; }
    }
}
```

***

[Event]
```css
/// <summary>
/// 지능형 정보, 비상벨 등의 이벤트가 발생하였을때 매니지먼트서버로부터 수신되는 이벤트
/// </summary>
public event Action<string, bool, SVMSEventInformation, XmlNode> SVMSEventNotified;
```

[Sample]
```css
eachManagerServer.SVMSEventNotified += (managementServerKey, isSuccess, SVMSEventInformation, originalActionStructure) =>
{
    if (isSuccess == true)
    {
        Console.WriteLine(managementServerKey + " >>> " + "GUID: " + SVMSEventInformation.DeviceGUID + ", Type: " + SVMSEventInformation.DeviceType + " >>> " + "event notified.");
    }
};
```

***
[Alarm List]
```xml
<?xml version="1.0" encoding="utf-8"?>
<alarmlist>
	<alarm key="" timelinekey="61" description="스케줄녹화" groupname="스트리밍서버 녹화" groupid="100" />
	<alarm key="" timelinekey="62" description="일반녹화" groupname="스트리밍서버 녹화" groupid="100" />
	<alarm key="" timelinekey="63" description="오디오녹화" groupname="스트리밍서버 녹화" groupid="100" />
	<alarm key="1" timelinekey="0" description="카메라무력화" groupname="지능형 알람" groupid="2" />
	<alarm key="2" timelinekey="1" description="침입" groupname="지능형 알람" groupid="2" />
	<alarm key="3" timelinekey="2" description="배회" groupname="지능형 알람" groupid="2" />
	<alarm key="4" timelinekey="3" description="쓰러짐" groupname="지능형 알람" groupid="2" />
	<alarm key="5" timelinekey="" description="역방향" groupname="지능형 알람" groupid="2" />
	<alarm key="6" timelinekey="4" description="도난" groupname="지능형 알람" groupid="2" />
	<alarm key="7" timelinekey="5" description="방치" groupname="지능형 알람" groupid="2" />
	<alarm key="8" timelinekey="6" description="가상펜스" groupname="지능형 알람" groupid="2" />
	<alarm key="9" timelinekey="" description="비감시영역" groupname="지능형 알람" groupid="2" />
	<alarm key="10" timelinekey="7" description="이동자계수" groupname="지능형 알람" groupid="2" />
	<alarm key="11" timelinekey="" description="PTZ" groupname="지능형 알람" groupid="2" />
	<alarm key="12" timelinekey="" description="프라이버시" groupname="지능형 알람" groupid="2" />
	<alarm key="13" timelinekey="" description="파노라마" groupname="지능형 알람" groupid="2" />
	<alarm key="14" timelinekey="9" description="얼굴검출" groupname="지능형 알람" groupid="2" />
	<alarm key="15" timelinekey="" description="흔들림감지" groupname="지능형 알람" groupid="2" />
	<alarm key="16" timelinekey="8" description="이상행동감지" groupname="지능형 알람" groupid="2" />
	<alarm key="17" timelinekey="" description="군중감시" groupname="지능형 알람" groupid="2" />
	<alarm key="18" timelinekey="" description="PTZ추적감시" groupname="지능형 알람" groupid="2" />
	<alarm key="19" timelinekey="11" description="주정차 감시" groupname="지능형 알람" groupid="2" />
	<alarm key="20" timelinekey="12" description="불법출입 감시" groupname="지능형 알람" groupid="2" />
	<alarm key="100" timelinekey="13" description="화재감시" groupname="지능형 알람" groupid="2" />
	<alarm key="101" timelinekey="14" description="번호판인식" groupname="지능형 알람" groupid="2" />
	<alarm key="200" timelinekey="17" description="DIO알람" groupname="지능형 알람" groupid="2" />
	<alarm key="300" timelinekey="" description="사이즈필터" groupname="지능형 알람" groupid="2" />
	<alarm key="301" timelinekey="" description="비감시영역" groupname="지능형 알람" groupid="2" />
	<alarm key="302" timelinekey="" description="안개제거" groupname="지능형 알람" groupid="2" />
	<alarm key="98" timelinekey="29" description="비명감시" groupname="지능형 알람" groupid="2" />
	<alarm key="99" timelinekey="28" description="움직임검출" groupname="지능형 알람" groupid="2" />
	<alarm key="21" timelinekey="22" description="달리기" groupname="지능형 알람" groupid="2" />
	<alarm key="22" timelinekey="23" description="이종복장" groupname="지능형 알람" groupid="2" />
	<alarm key="40" timelinekey="68" description="FMCS_UT" groupname="지능형 알람" groupid="2" />
	<alarm key="41" timelinekey="70" description="FMCS_GREEN" groupname="지능형 알람" groupid="2" />
	<alarm key="42" timelinekey="71" description="FMCS_GCS" groupname="지능형 알람" groupid="2" />
	<alarm key="51" timelinekey="24" description="실내 보호구 벗기" groupname="지능형 알람" groupid="2" />
	<alarm key="52" timelinekey="25" description="위험물 굴리기" groupname="지능형 알람" groupid="2" />
	<alarm key="53" timelinekey="26" description="위험물 밀기" groupname="지능형 알람" groupid="2" />
	<alarm key="54" timelinekey="58" description="실외 보호구 벗기" groupname="지능형 알람" groupid="2" />
	<alarm key="55" timelinekey="59" description="안전모 미착용" groupname="지능형 알람" groupid="2" />
	<alarm key="63" timelinekey="72" description="잔류자" groupname="지능형 알람" groupid="2" />
	<alarm key="64" timelinekey="73" description="난동" groupname="지능형 알람" groupid="2" />
	<alarm key="65" timelinekey="75" description="온도측정" groupname="지능형 알람" groupid="2" />
	<alarm key="66" timelinekey="76" description="수화물이동감지" groupname="지능형 알람" groupid="2" />
	<alarm key="70" timelinekey="32" description="군집" groupname="지능형 알람" groupid="2" />
	<alarm key="71" timelinekey="33" description="SOS_도움요청" groupname="지능형 알람" groupid="2" />
	<alarm key="72" timelinekey="34" description="SOS_비상상황" groupname="지능형 알람" groupid="2" />
	<alarm key="73" timelinekey="35" description="SOS_비상용품" groupname="지능형 알람" groupid="2" />
	<alarm key="74" timelinekey="36" description="SOS_비상완료" groupname="지능형 알람" groupid="2" />
	<alarm key="75" timelinekey="37" description="SOS_작업중단" groupname="지능형 알람" groupid="2" />
	<alarm key="25" timelinekey="52" description="정지차량감지" groupname="지능형 알람" groupid="2" />
	<alarm key="26" timelinekey="53" description="낙하물감지" groupname="지능형 알람" groupid="2" />
	<alarm key="27" timelinekey="54" description="역주행감지" groupname="지능형 알람" groupid="2" />
	<alarm key="28" timelinekey="55" description="보행자감지" groupname="지능형 알람" groupid="2" />
	<alarm key="102" timelinekey="10" description="연기감지" groupname="지능형 알람" groupid="2" />
	<alarm key="30" timelinekey="38" description="블랙리스트" groupname="지능형 알람" groupid="2" />
	<alarm key="60" timelinekey="64" description="들어감" groupname="지능형 알람" groupid="2" />
	<alarm key="61" timelinekey="65" description="나감" groupname="지능형 알람" groupid="2" />
	<alarm key="62" timelinekey="66" description="나타남/사라짐" groupname="지능형 알람" groupid="2" />
	<alarm key="199" timelinekey="74"  description="오디오감지" groupname="지능형 알람" groupid="2"/>
	<alarm key="900" timelinekey="" description="Attention알람" groupname="논리알람" groupid="13" />
	<alarm key="1000" timelinekey="15" description="시스템 통신 이상 복구" groupname="시스템 장애" groupid="10" />
	<alarm key="1001" timelinekey="15" description="시스템 통신 이상" groupname="시스템 장애" groupid="10" />
	<alarm key="1002" timelinekey="15" description="CPU 사용량 초과" groupname="시스템 장애" groupid="10" />
	<alarm key="1003" timelinekey="15" description="네트워크 사용량 초과" groupname="시스템 장애" groupid="10" />
	<alarm key="1004" timelinekey="15" description="메모리 사용량 초과" groupname="시스템 장애" groupid="10" />
	<alarm key="1005" timelinekey="15" description="디스크 사용량 초과" groupname="시스템 장애" groupid="10" />
	<alarm key="1006" timelinekey="15" description="디스크 읽기 오류" groupname="시스템 장애" groupid="10" />
	<alarm key="1007" timelinekey="15" description="디스크 쓰기 오류" groupname="시스템 장애" groupid="10" />
	<alarm key="1100" timelinekey="39" description="DIO 알람" groupname="알람입출력" groupid="3" />
	<alarm key="1101" timelinekey="40" description="IR" groupname="알람입출력" groupid="3" />
	<alarm key="1102" timelinekey="41" description="Entrance" groupname="알람입출력" groupid="3" />
	<alarm key="1103" timelinekey="42" description="Tension" groupname="알람입출력" groupid="3" />
	<alarm key="1104" timelinekey="43" description="UWB" groupname="알람입출력" groupid="3" />
	<alarm key="1105" timelinekey="44" description="radio" groupname="알람입출력" groupid="3" />
	<alarm key="1106" timelinekey="45" description="radar" groupname="알람입출력" groupid="3" />
	<alarm key="1200" timelinekey="20" description="출입자[승인]" groupname="세콤듀얼" groupid="6" />
	<alarm key="1201" timelinekey="20" description="출입자[거부]" groupname="세콤듀얼" groupid="6" />
	<alarm key="1220" timelinekey="20" description="방범" groupname="세콤듀얼" groupid="6" />
	<alarm key="1230" timelinekey="20" description="비상벨" groupname="세콤듀얼" groupid="6" />
	<alarm key="1231" timelinekey="20" description="화재" groupname="세콤듀얼" groupid="6" />
	<alarm key="1232" timelinekey="20" description="정전" groupname="세콤듀얼" groupid="6" />
	<alarm key="1300" timelinekey="18" description="FMS 얼굴인식" groupname="S1 페이스체크" groupid="4" />
	<alarm key="1301" timelinekey="18" description="FMS 얼굴인식[출입승인]" groupname="S1 페이스체크" groupid="4" />
	<alarm key="1302" timelinekey="18" description="FMS 얼굴인식[출입거부]" groupname="S1 페이스체크" groupid="4" />
	<alarm key="1400" timelinekey="19" description="비상벨 ON" groupname="이레시즈 비상벨" groupid="5" />
	<alarm key="1401" timelinekey="19" description="비상벨 OFF" groupname="이레시즈 비상벨" groupid="5" />
	<alarm key="1500" timelinekey="21" description="불꽃 감지" groupname="조계종 센서류" groupid="7" />
	<alarm key="1501" timelinekey="21" description="온도 감지" groupname="조계종 센서류" groupid="7" />
	<alarm key="1502" timelinekey="21" description="연기 감지" groupname="조계종 센서류" groupid="7" />
	<alarm key="1503" timelinekey="21" description="온도 차동 감지" groupname="조계종 센서류" groupid="7" />
	<alarm key="1504" timelinekey="21" description="연기 차동 감지" groupname="조계종 센서류" groupid="7" />
	<alarm key="1505" timelinekey="21" description="방범 감지" groupname="조계종 센서류" groupid="7" />
	<alarm key="1506" timelinekey="21" description="비상 전원" groupname="조계종 센서류" groupid="7" />
	<alarm key="1507" timelinekey="21" description="습도" groupname="조계종 센서류" groupid="7" />
	<alarm key="1508" timelinekey="21" description="온도" groupname="조계종 센서류" groupid="7" />
	<alarm key="1509" timelinekey="21" description="가스" groupname="조계종 센서류" groupid="7" />
	<alarm key="1510" timelinekey="21" description="물체 이동" groupname="조계종 센서류" groupid="7" />
	<alarm key="1520" timelinekey="21" description="배전반 이상" groupname="조계종 센서류" groupid="7" />
	<alarm key="1600" timelinekey="31" description="레이더 감지" groupname="레이더" groupid="8" />
	<alarm key="1700" timelinekey="30" description="광망펜스 감지" groupname="광망" groupid="9" />
	<alarm key="1701" timelinekey="30" description="광망입력 감지" groupname="광망" groupid="9" />
	<alarm key="1710" timelinekey="30" description="광망펜스 단선" groupname="광망" groupid="9" />
	<alarm key="1711" timelinekey="30" description="광망 케이스 열림" groupname="광망" groupid="9" />
	<alarm key="1800" timelinekey="" description="Failover 인계 시작" groupname="시스템" groupid="1" />
	<alarm key="1801" timelinekey="" description="Failover 인계 종료" groupname="시스템" groupid="1" />
	<alarm key="1802" timelinekey="" description="Failover 미디어 전송 시작" groupname="시스템" groupid="1" />
	<alarm key="1803" timelinekey="" description="Failover 미디어 전송 완료" groupname="시스템" groupid="1" />
	<alarm key="1804" timelinekey="" description="Failover 미디어 전송 중지" groupname="시스템" groupid="1" />
	<alarm key="1805" timelinekey="" description="Failover 미디어 전송 진행중" groupname="시스템" groupid="1" />
	<alarm key="1900" timelinekey="46" description="문 열림" groupname="V2서버" groupid="20" />
	<alarm key="1901" timelinekey="46" description="문 닫힘" groupname="V2서버" groupid="20" />
	<alarm key="1902" timelinekey="46" description="기기이상" groupname="V2서버" groupid="20" />
	<alarm key="1910" timelinekey="46" description="출입허가" groupname="V2서버" groupid="20" />
	<alarm key="1911" timelinekey="46" description="출입불가" groupname="V2서버" groupid="20" />
	<alarm key="1912" timelinekey="46" description="출입실패" groupname="V2서버" groupid="20" />
	<alarm key="1913" timelinekey="46" description="취식허가" groupname="V2서버" groupid="20" />
	<alarm key="1914" timelinekey="46" description="취식불가" groupname="V2서버" groupid="20" />
	<alarm key="1915" timelinekey="46" description="방범불가" groupname="V2서버" groupid="20" />
	<alarm key="1920" timelinekey="46" description="방범" groupname="V2서버" groupid="20" />
	<alarm key="1921" timelinekey="46" description="가스" groupname="V2서버" groupid="20" />
	<alarm key="1922" timelinekey="46" description="화재" groupname="V2서버" groupid="20" />
	<alarm key="1923" timelinekey="46" description="비상" groupname="V2서버" groupid="20" />
	<alarm key="1050" timelinekey="47" description="장력 케이스 열림" groupname="장력센서" groupid="21" />
	<alarm key="1051" timelinekey="47" description="장력 CH1 라인감지" groupname="장력센서" groupid="21" />
	<alarm key="1052" timelinekey="47" description="장력 CH1 펜스감지" groupname="장력센서" groupid="21" />
	<alarm key="1053" timelinekey="47" description="장력 CH2 라인감지" groupname="장력센서" groupid="21" />
	<alarm key="1054" timelinekey="47" description="장력 CH2 펜스감지" groupname="장력센서" groupid="21" />
	<alarm key="1055" timelinekey="47" description="장력 통신 이상" groupname="장력센서" groupid="21" />
	<alarm key="1056" timelinekey="47" description="장력 알람 발생" groupname="장력센서" groupid="21" />
	<alarm key="5100" timelinekey="48" description="엘리베이터 이상감지" groupname="엘리베이터" groupid="22" />
	<alarm key="5200" timelinekey="49" description="화재수신반 이상감지" groupname="동방전자 화재수신반" groupid="23" />
	<alarm key="5300" timelinekey="50" description="비상벨 이상감지" groupname="시스매니아 비상벨" groupid="24" />
	<alarm key="5400" timelinekey="51" description="주차관제 미등록차량감지" groupname="아마노 주차관제 시스템" groupid="25" />
	<alarm key="5401" timelinekey="51" description="주차관제 VIP차량입차" groupname="아마노 주차관제 시스템" groupid="25" />
	<alarm key="5402" timelinekey="51" description="주차관제 VIP차량출차" groupname="아마노 주차관제 시스템" groupid="25" />
	<alarm key="5403" timelinekey="51" description="주차관제 블랙리스트차량입차" groupname="아마노 주차관제 시스템" groupid="25" />
	<alarm key="5404" timelinekey="51" description="주차관제 블랙리스트차량출차" groupname="아마노 주차관제 시스템" groupid="25" />
	<alarm key="5500" timelinekey="56" description="이상음원 차량사고음원감지" groupname="이상음원 감지 시스템" groupid="26" />
	<alarm key="5501" timelinekey="56" description="이상음원 차량경적음원감지" groupname="이상음원 감지 시스템" groupid="26" />
	<alarm key="5502" timelinekey="56" description="이상음원 폭발음음원감지" groupname="이상음원 감지 시스템" groupid="26" />
	<alarm key="5503" timelinekey="56" description="이상음원 유리창파손음원감지" groupname="이상음원 감지 시스템" groupid="26" />
	<alarm key="5504" timelinekey="56" description="이상음원 비명음원감지" groupname="이상음원 감지 시스템" groupid="26" />
	<alarm key="5600" timelinekey="57" description="레이더존 감지" groupname="군후방용 레이더" groupid="27" />
	<alarm key="5601" timelinekey="57" description="레이더 템퍼 감지" groupname="군후방용 레이더" groupid="27" />
	<alarm key="5700" timelinekey="60" description="출입허가" groupname="출입통제" groupid="28" />
	<alarm key="5701" timelinekey="60" description="출입불가" groupname="출입통제" groupid="28" />
	<alarm key="5800" timelinekey="81" description="화재 알람" groupname="열화상시스템" groupid="32" />
	<alarm key="1010" timelinekey="15" description="시스템 장애" groupname="시스템 장애" groupid="10" />
	<alarm key="2000" timelinekey="15" description="서버 구동" groupname="시스템 장애" groupid="10" />
	<alarm key="2001" timelinekey="15" description="서버 정지" groupname="시스템 장애" groupid="10" />
	<alarm key="2002" timelinekey="15" description="장치 시작" groupname="시스템 장애" groupid="10" />
	<alarm key="2003" timelinekey="15" description="장치 중지" groupname="시스템 장애" groupid="10" />
	<alarm key="2004" timelinekey="15" description="CPU 권장 사용량(70%) 초과" groupname="시스템 장애" groupid="10" />
	<alarm key="2005" timelinekey="15" description="CPU 사용량 정상" groupname="시스템 장애" groupid="10" />
	<alarm key="2006" timelinekey="15" description="네트워크 권장 사용량(70%) 초과" groupname="시스템 장애" groupid="10" />
	<alarm key="2007" timelinekey="15" description="네트워크 사용량 정상" groupname="시스템 장애" groupid="10" />
	<alarm key="2008" timelinekey="15" description="메모리 권장 사용량(70%) 초과" groupname="시스템 장애" groupid="10" />
	<alarm key="2009" timelinekey="15" description="메모리 사용량 정상" groupname="시스템 장애" groupid="10" />
	<alarm key="2018" timelinekey="15" description="포트 접속 실패" groupname="시스템 장애" groupid="10" />
	<alarm key="2019" timelinekey="15" description="하드디스크 인식 불가" groupname="시스템 장애" groupid="10" />
	<alarm key="2020" timelinekey="15" description="영상저장 실패(하드디스크 저장공간 부족:10GB미만)" groupname="시스템 장애" groupid="10" />
	<alarm key="2021" timelinekey="15" description="영상저장 실패(하드디스크 저장공간 부족) 복구" groupname="시스템 장애" groupid="10" />
	<alarm key="2022" timelinekey="15" description="OS 사용자 권한 오류" groupname="시스템 장애" groupid="10" />
	<alarm key="2023" timelinekey="15" description="환경파일 쓰기 오류" groupname="시스템 장애" groupid="10" />
	<alarm key="2030" timelinekey="15" description="USB 동글 제거 오류" groupname="시스템 장애" groupid="10" />
	<alarm key="2040" timelinekey="15" description="일반 실패" groupname="시스템 장애" groupid="10" />
	<alarm key="2050" timelinekey="15" description="영상전송(RTSP) 포트 오픈 불가" groupname="시스템 장애" groupid="10" />
	<alarm key="2051" timelinekey="15" description="영상전송(RTSP) 포트 정상" groupname="시스템 장애" groupid="10" />
	<alarm key="2052" timelinekey="15" description="스냅샷 파일전송(FTP) 포트 오픈 불가" groupname="시스템 장애" groupid="10" />
	<alarm key="2053" timelinekey="15" description="스냅샷 파일전송(FTP) 포트 정상" groupname="시스템 장애" groupid="10" />
	<alarm key="2054" timelinekey="15" description="스냅샷 데이터 서버 포트 오픈 불가" groupname="시스템 장애" groupid="10" />
	<alarm key="2055" timelinekey="15" description="스냅샷 데이터서버 포트 정상" groupname="시스템 장애" groupid="10" />
	<alarm key="2056" timelinekey="15" description="페일오버(Failover) 포트 오픈 불가" groupname="시스템 장애" groupid="10" />
	<alarm key="2057" timelinekey="15" description="페일오버(Failover) 포트 정상" groupname="시스템 장애" groupid="10" />
	<alarm key="2058" timelinekey="15" description="영상 분석 오류" groupname="시스템 장애" groupid="10" />
	<alarm key="2059" timelinekey="15" description="영상 변환 오류" groupname="시스템 장애" groupid="10" />
	<alarm key="2060" timelinekey="15" description="서버 시간 동기화" groupname="시스템 장애" groupid="10" />
	<alarm key="2061" timelinekey="15" description="하드디스크 인식 불가 복구" groupname="시스템 장애" groupid="10" />
	<alarm key="2080" timelinekey="15" description="저장영상 삭제 실패" groupname="시스템 장애" groupid="10" />
	<alarm key="2081" timelinekey="15" description="저장 실패(하드디스크 저장공간 10GB미만) 지속발생" groupname="시스템 장애" groupid="10" />
	<alarm key="2082" timelinekey="15" description="영상저장 실패(OS미응답) 지속발생" groupname="시스템 장애" groupid="10" />
	<alarm key="2083" timelinekey="15" description="영상저장 실패(OS실패응답) 지속발생" groupname="시스템 장애" groupid="10" />
	<alarm key="2084" timelinekey="15" description="영상저장 실패(하드디스크 미인식)" groupname="시스템 장애" groupid="10" />
	<alarm key="2085" timelinekey="15" description="저장영상 삭제 실패 복구" groupname="시스템 장애" groupid="10" />
	<alarm key="2086" timelinekey="15" description="저장 실패(하드디스크 저장공간 부족) 지속발생 복구" groupname="시스템 장애" groupid="10" />
	<alarm key="2087" timelinekey="15" description="영상저장 실패(OS미응답) 지속발생 복구" groupname="시스템 장애" groupid="10" />
	<alarm key="2088" timelinekey="15" description="영상저장 실패(OS실패응답) 지속발생 복구" groupname="시스템 장애" groupid="10" />
	<alarm key="2089" timelinekey="15" description="영상저장 실패(하드디스크 미인식) 복구" groupname="시스템 장애" groupid="10" />
	<alarm key="2090" timelinekey="15" description="녹화 영상 로딩 시작" groupname="시스템 장애" groupid="10" />
	<alarm key="2091" timelinekey="15" description="녹화 영상 로딩 완료" groupname="시스템 장애" groupid="10" />
	<alarm key="2092" timelinekey="15" description="저장공간 부족(녹화 삭제)" groupname="시스템 장애" groupid="10" />
	<alarm key="2093" timelinekey="15" description="저장공간 확보(녹화 삭제 완료)" groupname="시스템 장애" groupid="10" />
	<alarm key="2094" timelinekey="15" description="녹화 상태 이상(미녹화)" groupname="시스템 장애" groupid="10" />
	<alarm key="3000" timelinekey="" description="카메라 시작" groupname="카메라 장애" groupid="11" />
	<alarm key="3001" timelinekey="" description="카메라 중지" groupname="카메라 장애" groupid="11" />
	<alarm key="3002" timelinekey="" description="카메라 프로파일 시작" groupname="카메라 장애" groupid="11" />
	<alarm key="3003" timelinekey="" description="카메라 프로파일 중지" groupname="카메라 장애" groupid="11" />
	<alarm key="3010" timelinekey="" description="카메라 접속 실패" groupname="카메라 장애" groupid="11" />
	<alarm key="3011" timelinekey="" description="카메라 포트 실패" groupname="카메라 장애" groupid="11" />
	<alarm key="3012" timelinekey="" description="카메라 ID/PW 불일치" groupname="카메라 장애" groupid="11" />
	<alarm key="3013" timelinekey="" description="카메라 사용자 접속 초과" groupname="카메라 장애" groupid="11" />
	<alarm key="3014" timelinekey="" description="카메라 연결 해제 실패" groupname="카메라 장애" groupid="11" />
	<alarm key="3015" timelinekey="" description="카메라 데이터 타임아웃 실패" groupname="카메라 장애" groupid="11" />
	<alarm key="3016" timelinekey="" description="카메라 접속 경로(URL) 오류" groupname="카메라 장애" groupid="11" />
	<alarm key="3017" timelinekey="" description="카메라 오디오 출력 미지원" groupname="카메라 장애" groupid="11" />
	<alarm key="3018" timelinekey="" description="카메라 중복 서버 URL 실패" groupname="카메라 장애" groupid="11" />
	<alarm key="3019" timelinekey="" description="카메라 제어 타임아웃 실패" groupname="카메라 장애" groupid="11" />
	<alarm key="3020" timelinekey="" description="카메라 데이터 송신 오류" groupname="카메라 장애" groupid="11" />
	<alarm key="3021" timelinekey="" description="카메라 오디오 미지원 오류" groupname="카메라 장애" groupid="11" />
	<alarm key="3022" timelinekey="" description="카메라 움직임검출 미지원 오류" groupname="카메라 장애" groupid="11" />
	<alarm key="3023" timelinekey="" description="카메라 DIO 미지원 오류" groupname="카메라 장애" groupid="11" />
	<alarm key="3024" timelinekey="" description="카메라 영상저장 실패(OS미응답)" groupname="카메라 장애" groupid="11" />
	<alarm key="3025" timelinekey="" description="카메라 영상저장 실패 복구" groupname="카메라 장애" groupid="11" />
	<alarm key="3030" timelinekey="" description="카메라 미지원 미디어" groupname="카메라 장애" groupid="11" />
	<alarm key="3031" timelinekey="" description="카메라 영상저장 실패(OS실패응답)" groupname="카메라 장애" groupid="11" />
	<alarm key="3032" timelinekey="" description="카메라 파일 읽기 실패" groupname="카메라 장애" groupid="11" />
	<alarm key="3033" timelinekey="" description="카메라 이벤트 녹화 오류" groupname="카메라 장애" groupid="11" />
	<alarm key="3034" timelinekey="" description="카메라 RTSP 서버 Timeout 오류" groupname="카메라 장애" groupid="11" />
	<alarm key="3040" timelinekey="" description="카메라 미지원 해상도 오류" groupname="카메라 장애" groupid="11" />
	<alarm key="3041" timelinekey="" description="녹화 상태 이상(미녹화)" groupname="카메라 장애" groupid="11" />
	<alarm key="3042" timelinekey="" description="카메라 FPS 이상" groupname="카메라 장애" groupid="11" />
	<alarm key="3043" timelinekey="" description="카메라 FPS 이상 복구" groupname="카메라 장애" groupid="11" />
	<alarm key="3044" timelinekey="" description="엣지스토리지 데이터 전송 시작" groupname="카메라 장애" groupid="11" />
	<alarm key="3045" timelinekey="" description="엣지스토리지 데이터 전송 중지" groupname="카메라 장애" groupid="11" />
	<alarm key="3046" timelinekey="" description="엣지스토리지 데이터 전송 종료" groupname="카메라 장애" groupid="11" />
	<alarm key="4001" timelinekey="" description="포트 접속" groupname="기타 장애" groupid="99" />
	<alarm key="4002" timelinekey="" description="녹화 파일 위변조" groupname="기타 장애" groupid="99" />
	<alarm key="5001" timelinekey="" description="카메라 영상 끊김 오류" groupname="시스템 장애" groupid="10" />
	<alarm key="5010" timelinekey="" description="서버 시간 동기화 실패" groupname="시스템 장애" groupid="10" />
	<alarm key="5011" timelinekey="" description="최대 지원 카메라 초과" groupname="시스템 장애" groupid="10" />
	<alarm key="5012" timelinekey="" description="카메라 녹화영상 일부 로딩실패" groupname="시스템 장애" groupid="10" />
	<alarm key="5021" timelinekey="" description="엣지스토리지 미지원" groupname="카메라 장애" groupid="11" />
	<alarm key="5022" timelinekey="" description="엣지 스토리지 데이터 없음" groupname="카메라 장애" groupid="11" />
	<alarm key="1750" timelinekey="69" description="탐지" groupname="센서웨이" groupid="30" />
	<alarm key="1751" timelinekey="79" description="함체열림" groupname="센서웨이" groupid="30" />
	<alarm key="" timelinekey="16" description="타카메라(지능형)" groupname="스트리밍서버 녹화" groupid="2" />
	<alarm key="" timelinekey="27" description="No_Alram" groupname="스트리밍서버 녹화" groupid="100" />
	<alarm key="1070" timelinekey="" description="IP 변경" groupname="이벤트이력" groupid="77" />
	<alarm key="1203" timelinekey="" description="하드디스크 인식" groupname="이벤트이력" groupid="77" />
	<alarm key="1205" timelinekey="20" description="시정" groupname="세콤듀얼" groupid="6" />
	<alarm key="1206" timelinekey="20" description="해정" groupname="세콤듀얼" groupid="6" />
	<alarm key="1207" timelinekey="20" description="출입문 닫힘" groupname="세콤듀얼" groupid="6" />
	<alarm key="1208" timelinekey="20" description="출입문 열림" groupname="세콤듀얼" groupid="6" />
	<alarm key="1209" timelinekey="20" description="시정 닫힘" groupname="세콤듀얼" groupid="6" />
	<alarm key="1210" timelinekey="20" description="시정 열림" groupname="세콤듀얼" groupid="6" />
	<alarm key="1211" timelinekey="20" description="해정 닫힘" groupname="세콤듀얼" groupid="6" />
	<alarm key="1212" timelinekey="20" description="해정 열림" groupname="세콤듀얼" groupid="6" />
	<alarm key="1213" timelinekey="20" description="출입문 열림이상" groupname="세콤듀얼" groupid="6" />
	<alarm key="1760" timelinekey="67" description="알람" groupname="ELFAR 진동센서 이벤트" groupid="31" />
	<alarm key="1761" timelinekey="67" description="실패" groupname="ELFAR 진동센서 이벤트" groupid="31" />
	<alarm key="1762" timelinekey="67" description="정상" groupname="ELFAR 진동센서 이벤트" groupid="31" />
	<alarm key="1763" timelinekey="67" description="Technical 이벤트" groupname="ELFAR 진동센서 이벤트" groupid="31" />
	<alarm key="1764" timelinekey="67" description="System 이벤트" groupname="ELFAR 진동센서 이벤트" groupid="31" />
	<alarm key="5900" timelinekey="" description="HDD 불량" groupname="NVR" groupid="33" />
	<alarm key="5901" timelinekey="" description="팬 불량" groupname="NVR" groupid="33" />
	<alarm key="5902" timelinekey="" description="온도 불량" groupname="NVR" groupid="33" />
	<alarm key="5910" timelinekey="" description="모션 감지" groupname="NVR 카메라" groupid="33" />
	<alarm key="5911" timelinekey="" description="DIO 입력" groupname="NVR 카메라" groupid="33" />
	<alarm key="6000" timelinekey="77" description="게이지 이벤트" groupname="아날로그 게이지" groupid="34" />
	<alarm key="6001" timelinekey="77" description="배터리 오류" groupname="아날로그 게이지" groupid="34" />
	<alarm key="6002" timelinekey="77" description="게이지 복구" groupname="아날로그 게이지" groupid="34" />
	<alarm key="6010" timelinekey="78" description="비상벨 알람" groupname="비상벨" groupid="35" />
	<alarm key="1011" timelinekey="80" description="NMS 이벤트" groupname="시스템 장애" groupid="36" />
</alarmlist>
```