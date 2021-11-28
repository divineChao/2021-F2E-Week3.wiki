他的流程會像這樣

action  
使用者觸發行為，發出action

reducer 
接收action(內部行為)，並更新state

effect 
接收action(外部行為，例如call API)，根據API結果再發出action


舉例1：
更新狀態 city => kaohsiung

1. 發出更新city的action
2. action被reducer接收到，reducer依據action類型更新state

舉例2：
取得API資料

1. 發出取得API資料的action
2. action被effect接收到，effect依據action類型呼叫service API，並依據結果再發出action(此action會攜帶response)
3. action被reducer接收到，reducer依據action類型更新state

this.city$ = store.select('city');
↑從store取得狀態city
其中city$是observable(可觀察物件)

this.city$.subscribe(resp => { this.city = resp; console.log("city:",resp); });
↑可觀察物件可以被subscribe(訂閱)，訂閱後只要city一發生改變，馬上會執行callback