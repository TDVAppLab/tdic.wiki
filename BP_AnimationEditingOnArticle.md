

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

### FR
Receive and display Json
- UI
  - EditInstanceDisplay : 
    - Object
      - instanceActionExecSettingRegistry
    - Function
      - none(loading included on Loadinstruction)
    - Render
      - table(display objects)
- store
  - InstructionStore
    - Object
      - instanceActionExecSettingAllArray
      - instanceActionExecSettingRegistry
    - Function
      - loadInstanceActionExecSettingAllArray
- model
  - InstanceActionExecSetting
    - Object
      - Add colmn id_instruct
- agent
  - Instructions.getInstanceActionClips



### AP
Passing in Json array format
- Controller
  - API.Controllers.InstructionController.GetInstanceActionClips
- Application
  - Application.Instruction.GetInstanceActionClips




## STEP3.Enable to edit animation execution settings in the UI(アニメーションの実行設定をUIで編集できるようにする)

### FR
Receive and display Json
- UI
  - EditInstanceDisplay : 
    - Object
      - none
    - Function
      - handleFormSubmitUpdateInstanceActionClips
    - Render
      - Editing UI on table(display objects)
- store
  - InstructionStore
    - Object
      - none
    - Function
      - updateInstanceActionClips
- model
  - none
- agent
  - Instructions.updateInstanceActionClips



### AP
Passing in Json array format
- Controller
  - API.Controllers.InstructionController.UpdateInstanceActionClips
- Application
  - Application.Instruction.UpdateInstanceActionClips