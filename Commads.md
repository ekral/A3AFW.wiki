# Commands

## Volání metody bez parametru pomocí delegáta

  - Ukázka zjednodušené verze [RelayCommandu](https://github.com/ekral/A3AFW/blob/master/WpfAppStudents/RelayCommand.cs), která jen volá metodu bez parametru pomocí delegáta.
```c#
private Action _action;  

public void Execute(object parameter)
{
    _action?.Invoke();
}
```