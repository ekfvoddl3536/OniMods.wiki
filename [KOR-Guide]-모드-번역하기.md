# 소개
새롭게 적용된 번역 시스템을 사용하면, 다국어 번역 및 다수의 모드를 지원할 수 있습니다.  
튜토리얼에서는 `고급 발전기+ V2.0` 모드를 영어로 번역하는 방법에 대해서 다뤄보겠습니다.  
  
## 사전 준비
가장 먼저, 일반적으로 모딩을 하는 방법과 매우 흡사하기 때문에 [이 포스트](https://cafe.naver.com/oniforum/13956)를 참고하여 `로컬 복사`를 `False`로 설정하는 부분까지만 따라해주시길 바랍니다.  
  
이제 게임을 켜서 번역할 모드(튜토리얼에서는 `고급 발전기+ V2.0`)를 활성화하고 재시작하여 한 번 이상 모드를 로드하는 작업을 수행합니다.  
  
모드가 기본 언어로 정상적으로 로드되었다면, 모드가 설치된 폴더에 `txt` 파일 하나가 출력되었을 것입니다.  
![img_01](https://user-images.githubusercontent.com/42625666/159784972-5b434704-c347-434b-9eeb-700ca31b4c7d.png)  
  
파일 이름에서 알 수 있듯이 인코딩이 `UTF-16LE`인 `txt` 파일 입니다.  
`txt` 파일 속에는 모드가 `텍스트` 로딩에 사용하는 `UUID`와 기본 언어로 작성한 `텍스트`가 열거돼있습니다.  
`#`으로 시작하는 줄은 주석이며, 실제로 번역할 때는 고려하지 않아도 되는 줄입니다.  
또한, `UUID` 문자열과 각 `텍스트`들의 끝에는 2개의 줄바꿈 문자가 기본적으로 삽입돼있습니다.  
  
실제로 파일을 열어보면 아래와 같이 보이게됩니다:  
![img_02](https://user-images.githubusercontent.com/42625666/159785603-f595fce4-91d1-4a7f-857c-49e2fa6b5ce1.png)
  
이제 방금전 만든 C# 라이브러리 프로젝트에서 소스 코드를 작성을 시작해보겠습니다.
우선, `0SuperComicLib.ModONI.dll`의 참조를 추가해야합니다.  
`dll` 파일은 모드와 함께 배포된 것을 사용해도 좋으며, [여기서](https://github.com/ekfvoddl3536/OniMods/releases/tag/NB-220324-STABLE) 내려받아서 사용해도 좋습니다.  
  
전체적인 모습과 구조는 다음과 같습니다:  
![img_03](https://user-images.githubusercontent.com/42625666/159786015-d37079ba-d4bf-4a92-83b6-516c2b9f209a.png)  
  
`MyFirstTranslateMod`는 `UUID` 값 `e75e01c8-6e42-4d8a-a395-c785040d24a7`(=`고급 발전기+ V2.0`)를 사용하는 모드의 텍스트를 번역합니다.  
다음 예시와 같이 원본 텍스트에 개행이 존재하는 경우:  
```txt
# strings index: [4]
이 시설은 배관을 요구하지 않으며, 비료를 만듭니다.
주기적으로 만들어진 비료를 비워야합니다.


```
프로그래밍할 때 다음과 같이 합니다:  
```csharp
protected override void OnInitialize()
{
     string newLine = System.Environment.NewLine;
     texts_ = new string[]
     {
          // strings index [4] 시작:
          "첫번째 줄" + newLine +
          "두번째 줄",

          // strings index [5] 시작:
     };
}
```
  
`MainLanguage` 속성의 반환 값이 `Unspecified`인 경우 `영어`로 간주합니다.  
  
`ModLoading`과 같이 `KMod.UserMod2`에서 파생되는 `class`는 각 모드 당 최대 하나만 존재해야합니다.  
또한, `OnLoad`에서 `base.OnLoad`를 호출하지 마세요.  
  
프로젝트를 빌드하고, `내 문서\Klei\OxygenNotIncluded\mods\local` 하위에 원하는 이름으로 폴더를 하나 만들고 해당 폴더에 `0SuperComicLib.ModONI.dll`과 `<프로젝트 이름>.dll`를 옮겨주세요.  
끝으로 `mod_info.yaml`를 만들고 다음과 같이 내용을 채웁니다.  
```yaml
supportedContent: ALL
minimumSupportedBuild: 498381
APIVersion: 2
version: 1.0.0
```
최종적으로 다음과 같은 형태로 한 폴더에 배치돼있어야합니다:  
![img_04](https://user-images.githubusercontent.com/42625666/159787277-b40ac321-d809-4028-bd79-77f74d29c472.png)  
  
게임을 켜고, 모드 목록에서 원본 문자열을 사용하는 모드의 로드 순서를 더 뒤쪽으로 배치합니다.  
튜토리얼의 경우 `고급 발전기+ V2.0`을 번역하는 모드이므로, `고급 발전기+ V2.0` 모드가 더 나중에 로딩돼야합니다.  
  
![img_05](https://user-images.githubusercontent.com/42625666/159788136-00f0c5ab-1c24-4536-b8cb-78bca1bf5a45.png)  
  
## 게임에서 확인
모든게 정상적이었다면, 다음과 같이 번역된 텍스트로 모드가 실행됩니다.  
![img_06](https://user-images.githubusercontent.com/42625666/159788202-5da78bd2-533f-45ff-912d-90fdcd41b40a.png)  
  
# 여러개의 모드 번역 지원
하나의 번역 모드로 여러개의 모드 번역을 지원할 수 있습니다.  
각각의 모드가 사용하는 `UUID` 값이 모두 다르므로, `UUID` 값과 해당 모드가 사용하는 `텍스트`만 알고있다면 미리 번역하여 하나의 모드로 만들어낼 수 있습니다.  
```csharp
using SuperComicLib.ModONI;
using System;

namespace AllInOne 
{
    public class ModLoading : KMod.UserMod2
    {
        public override void OnLoad(HarmonyLib.Harmony harmony)
        {
            new Translation_01();
            new Translation_02();
            // ... more ...
        }
    }

    public class Translation_01 : ModLocalization
    {
        // UUID를 임의로 설정하였습니다. 실제로는 적용되지 않습니다.
        public Translation_01() : base(Guid.Parse("5b14c90d-a27d-4296-9232-78fbff13e48e"))
        {
        }

        public override Localization.Language MainLanguage => Localization.Language.Unspecified;

        protected override void OnInitialize()
        {
            texts_ = new string[]
            {
                // ... 번역된 텍스트 ...
            };
        }
    }

    public class Translation_02 : ModLocalization
    {
        // UUID를 임의로 설정하였습니다. 실제로는 적용되지 않습니다.
        public Translation_02() : base(Guid.Parse("b68d728a-b703-413f-8391-c4c3c3f52e2b"))
        {
        }

        public override Localization.Language MainLanguage => Localization.Language.Unspecified;

        protected override void OnInitialize()
        {
            texts_ = new string[]
            {
                // ... 번역된 텍스트 ...
            };
        }
    }

    // ..... more ....
}
```
  
## 다국어 지원
다수의 모드를 지원할 수 있었던 것과 비슷하게, 하나의 `UUID` 값을 공유하면 다국어 번역을 지원할 수 있습니다.  
다국어를 지원하게되는 경우, 하나의 `UUID`를 중복해서 사용하게되므로 반드시 하나의 번역 모드 (언어)만 로드해야합니다.  
  
가령 같은 `UUID` 값을 사용해 `영어`와 `일본어`로 각각 번역한 경우 `ModLoading`에서 둘 중 하나의 클래스만 생성해야 합니다.  
  
```csharp
public class LocaleJP : ModLocalization
{
    public LocaleJP() : base(Guid.Parse("5b14c90d-a27d-4296-9232-78fbff13e48e"))
    {
    }

    public override Localization.Language MainLanguage => Localization.Language.Japanese;

    protected override void OnInitialize()
    {
        texts_ = new string[]
        {
            "こんにちは",
        };
    }
}

// LocaleJP와 같은 UUID (5b14c90d-a27d-4296-9232-78fbff13e48e)를 사용합니다
public class LocaleEN : LocaleJP 
{
    public override Localization.Language MainLanguage => Localization.Language.Unspecified;

    protected override void OnInitialize()
    {
        texts_ = new string[]
        {
            "Hello",
        };
    }
}
```