## 🔥 문제점
`TableView`의 해당 `Cell`을 스와이프하여 삭제하는 방법으로 구현하던 중, <br>
`RxTableViewSectionedReloadDataSource`의 `sectionModels` 프로퍼티가 `get-only` 프로퍼티라 삭제가 완료된 `Section`으로 변경이 불가능했다.
![스크린샷 2023-07-03 오후 6 13 49](https://github.com/jsa0224/ios-second-hand-RxSwift/assets/94514250/c9fa84a5-aeec-42aa-afb9-31898a4992ac)

## 🧯 문제해결
`BehaviorSubject`으로 `Section`을 구성하는 형태로 변경, `BehaviorSubject`에서 변경된 내용을 `onNext`함으로 문제가 해결되었다.
```swift
private var tableViewItemSubject = BehaviorSubject<[ItemSection]>(value: [])

...

output
    .itemList
    .withUnretained(self)
    .map { owner, item in
        [ItemSection(items: item)]
    }
    .bind(to: tableViewItemSubject)
    .disposed(by: disposeBag)

tableViewItemSubject
    .distinctUntilChanged()
    .bind(to: self.tableView.rx.items(dataSource: itemListDataSource))
    .disposed(by: self.disposeBag)

...

output.deleteAlertAction
    .observe(on: MainScheduler.instance)
    .withUnretained(self)
    .bind(onNext: { owner, output in
        switch output.0 {
        case .delete:
            guard var section = try? self.tableViewItemSubject.value() else { return }
            section[output.1.section].items.remove(at: output.1.item)
            owner.tableViewItemSubject.onNext(section)
            owner.tableView.reloadData()
        default:
            break
        }
    })
    .disposed(by: disposeBag)
```