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

