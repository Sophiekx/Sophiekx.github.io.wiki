feature：基于Ts、支持 SSR、无闭包问题、丰富的基础&高级 Hooks。求场生态当作高调

## API
```
// request
useRequest：异步数据管理的 Hooks，通过插件式组织代码。目前已有能力包括：自动请求/手动请求、轮询、防抖、节流、屏幕聚焦重新请求、错误重试、loading delay、SWR、缓存

 
// Scene
useAntdTable：基于 useRequest 实现，封装了常用的 Ant Design Form 与 Ant Design Table 联动逻辑，并且同时支持 antd v3 和 v4。
useFusionTable：基于 useRequest 实现，封装了常用的 Fusion Form 与 Fusion Table 联动逻辑。
useInfiniteScroll：封装了常见的无限滚动逻辑。基于 useRequest 实现，封装了常见的分页逻辑。
usePagination：基于 useRequest 实现，封装了常见的分页逻辑。
useDynamicList：管理动态列表状态，并能生成唯一 key 的 Hook。
useVirtualList：提供虚拟化列表能力的 Hook，用于解决展示海量数据渲染时首屏渲染缓慢和滚动卡顿问题。
useHistoryTravel：管理状态历史变化记录，方便在历史记录中前进与后退。
useNetwork：管理网络连接状态的 Hook。
useSelections：管理网络连接状态的 Hook。
useCountDown：用于管理倒计时的 Hook。
useCounter：管理计数器的 Hook。
useTextSelection：实时获取用户当前选取的文本内容及位置。
useWebSocket：用于处理 WebSocket 的 Hook。
 
// LifeCycle
useMount：只在组件初始化时执行的 Hook。
useUnmount：在组件卸载（unmount）时执行的 Hook。
useUnmountedRef：获取当前组件是否已经卸载的 Hook。
 
// State
useSetState：管理 object 类型 state 的 Hooks，用法与 class 组件的 this.setState 基本一致。
useBoolean：管理 boolean 状态的 Hook。
useToggle：用于在两个状态值间切换的 Hook。
useUrlState：通过 url query 来管理 state 的 Hook。
useCookieState：将状态存储在 Cookie 中的 Hook 。
useLocalStorageState：将状态存储在 localStorage 中的 Hook。
useSessionStorageState：将状态存储在 sessionStorage 中的 Hook。
useDebounce：用来处理防抖值的 Hook。
useThrottle：用来处理节流值的 Hook。
useMap：管理 Map 类型状态的 Hook。
useSet：管理 Set 类型状态的 Hook。
usePrevious：保存上一次状态的 Hook。
useRafState：只在 requestAnimationFrame callback 时更新 state，一般用于性能优化。
useSafeState：用法与 React.useState 完全一样，但是在组件卸载后异步回调内的 setState 不再执行，避免因组件卸载后更新状态而导致的内存泄漏。
useGetState：给 React.useState 增加了一个 getter 方法，以获取当前最新值。
useResetState：提供重置 state 方法的 Hooks，用法与 React.useState 基本一致。

// Effect
useUpdateEffect：用法等同于 useEffect，但是会忽略首次执行，只在依赖更新时执行。
useUpdateLayoutEffect：用法等同于 useLayoutEffect，但是会忽略首次执行，只在依赖更新时执行。
useAsyncEffect：useEffect 支持异步函数。
useDebounceEffect：为 useEffect 增加防抖的能力。
useDebounceFn：用来处理防抖函数的 Hook。
useThrottleFn：用来处理函数节流的 Hook。
useThrottleEffect：为 useEffect 增加节流的能力。
useDeepCompareEffect：用法与 useEffect 一致，但 deps 通过 react-fast-compare 进行深比较。
useDeepCompareLayoutEffect：用法与 useLayoutEffect 一致，但 deps 通过 react-fast-compare 进行深比较。
useInterval：可以处理 setInterval 的 Hook。
useRafInterval：用 requestAnimationFrame 模拟实现 setInterval，API 和 useInterval 保持一致，好处是可以在页面不渲染的时候停止执行定时器，比如页面隐藏或最小化等。
useTimeout：可以处理 setTimeout 计时器函数的 Hook。
useRafTimeout：用 requestAnimationFrame 模拟实现 setTimeout，API 和 useTimeout 保持一致，好处是可以在页面不渲染的时候不触发函数执行，比如页面隐藏或最小化等。
useLockFn：用于给一个异步函数增加竞态锁，防止并发执行。
useUpdate：useUpdate 会返回一个函数，调用该函数会强制组件重新渲染。

// Dom
useEventListener：优雅的使用 addEventListener。
useClickAway：监听目标元素外的点击事件。
useDocumentVisibility：监听页面是否可见，参考 visibilityState API
useDrop & useDrag：处理元素拖拽的 Hook。
useEventTarget：常见表单控件(通过 e.target.value 获取表单值) 的 onChange 跟 value 逻辑封装，支持自定义值转换和重置功能。
useExternal：动态注入 JS 或 CSS 资源，useExternal 可以保证资源全局唯一。
useTitle：用于设置页面标题。
useFavicon：设置页面的 favicon。
useFullscreen：管理 DOM 全屏的 Hook。
useHover：监听 DOM 元素是否有鼠标悬停。
useMutationObserver：一个监听指定的 DOM 树发生变化的 Hook，参考 MutationObserver
useInViewport：观察元素是否在可见区域，以及元素可见比例。更多信息参考 Intersection Observer API。
useKeyPress：监听键盘按键，支持组合键，支持按键别名。
useLongPress：监听目标元素的长按事件。
useMouse：监听鼠标位置。
useResponsive：获取响应式信息。
useScroll：监听元素的滚动位置。
useSize：监听 DOM 节点尺寸变化的 Hook。
useFocusWithin：监听当前焦点是否在某个区域之内，同 css 属性 :focus-within。

// Advanced
useControllableValue：组件的状态既可以自己管理，也可以被外部控制。
useCreation：useMemo 或 useRef 的替代品。
useEventEmitter：在多个组件之间进行事件通知。
useIsomorphicLayoutEffect：在 SSR 模式下，使用 useLayoutEffect 时，会出现以下警告，为了避免该警告，可以使用 useIsomorphicLayoutEffect 代替 useLayoutEffect。
useLatest：返回当前最新值的 Hook，可以避免闭包问题。
useMemoizedFn：持久化 function 的 Hook，一般情况下，可以使用 useMemoizedFn 完全代替 useCallback。
useReactive：提供一种数据响应式的操作体验，定义数据状态不需要写useState，直接修改属性即可刷新视图。

// Dev
useTrackedEffect：追踪是哪个依赖变化触发了 useEffect 的执行。
useWhyDidYouUpdate：帮助开发者排查是哪个属性改变导致了组件的 rerender。
```


## Usage


## 原理
