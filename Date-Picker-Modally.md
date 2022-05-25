![image](https://user-images.githubusercontent.com/70251136/170260635-7971e901-7c14-479f-8b10-a024b83ce3a8.png)


modal로 띄워지는 DatePicker를 구현하고 싶어 여러 시도를 해보았고, [alerts-and-pickers](https://github.com/dillidon/alerts-and-pickers) 라이브러리의 오픈 소스를 보고 조금 더 커스텀하게 구현하였음

```swift
class DatePickerViewController: UIViewController {
    typealias Action = (Date) -> Void
    var action: Action?
    
    override func viewDidLoad() {
        super.viewDidLoad()
    }
    
    private let datePicker: UIDatePicker = {
        let datePicker = UIDatePicker()
        datePicker.datePickerMode = .date
        datePicker.preferredDatePickerStyle = .wheels
        datePicker.locale = Locale(identifier: "ko_KR")
        return datePicker
    }()
    
    required init(
        date: Date? = Date().yesterday,
        minimumDate: Date? = Date(timeIntervalSince1970: 1388070000), // 1388070000: Bithumb Public API Bitcoin Candlestick 가장 오래된 UTC 시간
        action: Action?
    ) {
        super.init(nibName: nil, bundle: nil)
        datePicker.date = Date().yesterday
        datePicker.setDate(date ?? Date().yesterday, animated: false)
        datePicker.minimumDate = minimumDate
        datePicker.maximumDate = Date().yesterday
        self.action = action
    }
    
    required init?(coder: NSCoder) {
        super.init(coder: coder)
    }
    
    override func loadView() {
        view = datePicker
    }
    
    deinit {
        action?(datePicker.date)
    }
}
```

```swift
private extension UIAlertController {
    func addDatePicker(
        date: Date?,
        action: DatePickerViewController.Action?
    ) {
        let datePicker = DatePickerViewController(date: date, action: action)
        setValue(datePicker, forKey: "contentViewController")
    }
}
```