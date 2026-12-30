# Monitor changes across appearances

When the catalog is observable and the presenter stores a separate title, register inside `onAppear()`.

```swift
func onAppear() {
    #MonitorChange(of: catalog.title, initial: true) { _, title in
        self.title = title
    }
}
```

`initial: true` supplies the current value immediately with a nil previous value. Omit it for subsequent changes only. Registration deduplicates by call site. Registration in `init` misses reappearance. Manual Presenter conformance silently loses monitoring storage. Check disappearance and re-entry when observation changes.
