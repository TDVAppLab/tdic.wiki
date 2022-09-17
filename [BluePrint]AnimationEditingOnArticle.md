### FR
- button
  - Reset Action Json Button
  - Update Setting Button

- store
- model
- agent
### AP
- Controller
- Application
- Model or Dto
### DB
- Colomn

## STEP1. UIからの操作でオブジェクトをリセットする



### FR
- UI
  - EditInstanceDisplay : button : Reset Action Json Button
- store
  - resetInstanceDisplay(id_article:number)(per resetInstanceDisplay)
- model
  - InstanceActionExecSetting
- agent
  - Instructions.resetInstanceActionClips
### AP
- Controller
  - API.Controllers.InstructionController.resetInstanceActionClips
- Application
  - Application.Instruction.resetInstanceActionClips
- Model or DtO
  - InstanceActionExecSettingDtO

## STEP2. Display animation execution settings in the UI(アニメーションの実行設定をUIに表示する)