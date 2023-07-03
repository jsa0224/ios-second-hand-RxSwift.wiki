## 🔥 문제점
`HomeView`가 로딩되었을 떄, 사용자가 기존에 관심상품을 등록했다면, 기존의 비어있던 ♡ 모양의 버튼(`favoriteButton`)이 ❤️ 형태로 선택되어있게끔 표현하고 싶었다. <br>
그래서 관심상품으로 선택되었는지 판별하는 `favorite` 프로퍼티(Bool 타입)와 `favoriteButton`의 `isSelected` 프로퍼티 값을 동일하게 두려고 했다. <br>
하지만 `HomeView`의 데이터가 서버 데이터라는 것을 간과하고 있었다. <br>
관심상품은 코어데이터에 저장하고 있었기 때문에, 서버 데이터의 `favorite` 프로퍼티는 `false`의 `defalut`값을 가지고 있어 내 의도대로 실행되지 않았다.

## 🧯 문제해결
서버 데이터의 `id`와 코어데이터의 `id`를 비교하여 해당 `id`가 일치한다면 코어데이터의 `favorite` 프로퍼티 값을 가져와 `isSelected` 프로퍼티와 동일하게 두었다.
```swift
// GridCellViewModel
let isSelected = input.didShowFavoriteButton
    .withUnretained(self)
    .flatMap { owner, id in
        owner
            .itemUseCase
            .fetch(with: id)
    }
    .map { item in
        guard let item else { return false }
        return item.favorites
    }

// ItemGridCollectionViewCell
output?
    .isSelected
    .observe(on: MainScheduler.instance)
    .bind(to: itemView.favoriteButton.rx.isSelected)
    .disposed(by: disposeBag)
```