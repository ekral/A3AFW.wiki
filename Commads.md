# Commands

## Použití commandu bez parametru

  - Ukázka zjednodušené verze [RelayCommandu](https://github.com/ekral/A3AFW/blob/master/WpfAppStudents/RelayCommand.cs), která jen volá metodu bez parametru pomocí delegáta.
```c#
private Action _action;  

public void Execute(object parameter)
{
    _action?.Invoke();
}
```

## Použití commandu s parametrem

- Ukázka použití [RelayCommandu](https://github.com/ekral/A3AFW/blob/master/WpfAppCounter/RelayCommand.cs) atributu **CommandParameter** pro předávání parametrů
```c#
<Button Content="Přičti 1" Command="{Binding CommandZmena}" CommandParameter="1" />

```
