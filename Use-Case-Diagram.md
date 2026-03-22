
<img width="777" height="1077" alt="image" src="https://github.com/user-attachments/assets/35e3bea3-80c2-4f5a-a74b-ec23d26dc985" />


```plantuml
@startuml
left to right direction
skinparam packageStyle rectangle

actor "Browser User" as BrowserUser
actor "Verified Worker" as Worker
actor "Admin" as Admin
actor "Wallet Extension" as Wallet

rectangle "Worker Actions" {
    usecase "Connect Wallet" as ConnectWallet
    usecase "Start Execution" as StartExecution
    usecase "Stop Execution" as StopExecution
    usecase "Fetch Stats" as FetchStats
    usecase "View Live Scheduler Panel" as ViewLiveSchedulerPanel
    usecase "View Payment History" as ViewPaymentHistory
    usecase "View Current Assignment" as ViewCurrentAssignment
    usecase "Approve Wallet\nVerification Request" as ApproveWalletVerificationRequest
}

rectangle "Admin Management" {
    usecase "Upload Workflow" as UploadWorkflow
    usecase "Activate Workflow" as ActivateWorkflow
    usecase "Delete Workflow" as DeleteWorkflow
    usecase "Reset DB Node State" as ResetDBNodeState
    usecase "Select Active Workflow" as SelectActiveWorkflow
    usecase "Select Topology Mode" as SelectTopologyMode
}

BrowserUser <|-- Worker
BrowserUser -[hidden]-> Worker

BrowserUser --> ConnectWallet
BrowserUser --> ViewLiveSchedulerPanel

Worker --> ViewLiveSchedulerPanel
Worker --> StartExecution
Worker --> StopExecution
Worker --> FetchStats
Worker --> ViewPaymentHistory
Worker --> ViewCurrentAssignment

Admin --> UploadWorkflow
Admin --> ActivateWorkflow
Admin --> DeleteWorkflow
Wallet --> ApproveWalletVerificationRequest

ConnectWallet .> ApproveWalletVerificationRequest : <<include>>
ActivateWorkflow .> SelectActiveWorkflow : <<include>>
ActivateWorkflow .> SelectTopologyMode : <<include>>
ResetDBNodeState .> ActivateWorkflow : <<extend>>
@enduml
```