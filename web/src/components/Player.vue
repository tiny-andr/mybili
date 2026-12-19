<template>
    <div id="artplayer" ref="$container" class="w-full md:flex-1 artplayer-app"></div>
</template>
<script lang="ts" setup>
import { onMounted, ref, shallowRef, onBeforeUnmount } from 'vue';
import Artplayer from 'artplayer'
import artplayerPluginDanmuku, { type Option } from 'artplayer-plugin-danmuku';
import { type Option as DanmakuOption } from  'artplayer-plugin-danmuku';

const DANMAKU_CONFIG_KEY = 'mybili_danmaku_config'
// 插件速度档位从 10/7.5/5/2.5/1 改成 20/15/10/5/2（每档慢一倍），旧存档要折算
const DANMAKU_CONFIG_VER = 2
const OLD_SPEED_MAP: Record<string, number> = { '10': 20, '7.5': 15, '5': 10, '2.5': 5, '1': 2 }

// 弹幕密度：每秒最多显示几条，0 = 不限
const DENSITY_KEY = 'mybili_density_limit'
const DENSITY_STEPS = [0, 20, 12, 8, 5, 3, 2, 1]
const DENSITY_DEFAULT = 3

// 隐藏重复弹幕：同一画面已经有同文弹幕时，后面那条不放出来
const DEDUPE_KEY = 'mybili_dedupe_enabled'
const DEDUPE_DEFAULT = true

// 单集循环：播完自动从头再来，默认关
const LOOP_KEY = 'mybili_player_loop'

const art = shallowRef<Artplayer | null>(null)
const $container = ref<HTMLDivElement | null>(null)
const densityLimit = ref(DENSITY_DEFAULT)
const dedupeEnabled = ref(DEDUPE_DEFAULT)
const loopEnabled = ref(false)
// 未过滤的全量弹幕，改密度/去重时在它上面重新过滤，不用重新请求接口
let fullDanmaku: any[] = []

// 定义事件
const emit = defineEmits<{
    ready: []
}>()

const props = defineProps<{
    danmaku: any[]
    url: string
}>()

/**
 * 从 localStorage 读取弹幕配置
 */
const loadDanmakuConfig = (): Partial<Option> | null => {
    try {
        const saved = localStorage.getItem(DANMAKU_CONFIG_KEY)
        if (saved) {
            const config = JSON.parse(saved)
            if (config.ver !== DANMAKU_CONFIG_VER) {
                // 旧档位的 speed 按新表折算，折算不到的删掉走默认值（留着 undefined 会盖掉默认值）
                const mapped = OLD_SPEED_MAP[String(config.speed)]
                if (mapped) config.speed = mapped
                else delete config.speed
                config.ver = DANMAKU_CONFIG_VER
                localStorage.setItem(DANMAKU_CONFIG_KEY, JSON.stringify(config))
            }
            return config
        }
    } catch (error) {
        console.error('读取弹幕配置失败:', error)
    }
    return null
}

/**
 * 保存弹幕配置到 localStorage
 * 只保存预设中的 key
 */
const saveDanmakuConfig = (config: DanmakuOption) => {
    try {
        const configToSave: Partial<Option> = {
            speed: config.speed,
            antiOverlap: config.antiOverlap,
            synchronousPlayback: config.synchronousPlayback,
            fontSize: config.fontSize,
            theme: config.theme,
            margin: config.margin,
            modes: config.modes,
        } as Partial<Option>
        ;(configToSave as any).ver = DANMAKU_CONFIG_VER
        localStorage.setItem(DANMAKU_CONFIG_KEY, JSON.stringify(configToSave))
        console.log('弹幕配置已保存:', configToSave)
    } catch (error) {
        console.error('保存弹幕配置失败:', error)
    }
}

const loadDensityLimit = () => {
    const raw = localStorage.getItem(DENSITY_KEY)
    // 注意 Number(null) 是 0，会和「不限」档撞上，没存过必须按默认值走
    const saved = raw === null ? NaN : Number(raw)
    densityLimit.value = DENSITY_STEPS.includes(saved) ? saved : DENSITY_DEFAULT
}

const saveDensityLimit = () => {
    try {
        localStorage.setItem(DENSITY_KEY, String(densityLimit.value))
    } catch (error) {
        console.error('保存弹幕密度失败:', error)
    }
}

const densityLabel = () => (densityLimit.value ? `${densityLimit.value} 条/秒` : '不限')

/**
 * 读取「隐藏重复弹幕」开关
 * 没存过按默认开；存过就按存档值（0 是关闭，不能被当成「没存过」）
 */
const loadDedupe = () => {
    const saved = localStorage.getItem(DEDUPE_KEY)
    dedupeEnabled.value = saved === null ? DEDUPE_DEFAULT : saved === '1'
}

/** 保存「隐藏重复弹幕」开关 */
const saveDedupe = () => {
    try {
        localStorage.setItem(DEDUPE_KEY, dedupeEnabled.value ? '1' : '0')
    } catch (error) {
        console.error('保存弹幕去重开关失败:', error)
    }
}

/** 读取「单集循环」开关，没存过按关闭走 */
const loadLoop = () => {
    loopEnabled.value = localStorage.getItem(LOOP_KEY) === '1'
}

/** 保存「单集循环」开关 */
const saveLoop = () => {
    try {
        localStorage.setItem(LOOP_KEY, loopEnabled.value ? '1' : '0')
    } catch (error) {
        console.error('保存单集循环开关失败:', error)
    }
}

/**
 * 按秒分桶、每桶等间隔抽样，超出的直接丢弃（延后会让弹幕落到错误的时间点）
 * 入参必须按 time 升序，见 sortByTime
 */
const sortByTime = (list: any[]) => list.slice().sort((a, b) => a.time - b.time)

const densityFilter = (list: any[]): any[] => {
    const limit = densityLimit.value
    if (!limit || !list.length) return list
    const out: any[] = []
    let i = 0
    while (i < list.length) {
        const sec = Math.floor(list[i].time)
        let j = i + 1
        while (j < list.length && Math.floor(list[j].time) === sec) j++
        const count = j - i
        if (count <= limit) {
            for (let k = i; k < j; k++) out.push(list[k])
        } else {
            for (let m = 0; m < limit; m++) out.push(list[i + Math.floor(m * count / limit)])
        }
        i = j
    }
    return out
}

/**
 * 弹幕文本归一键：只压空白和大小写，不碰标点（「666」和「666！」算两条）
 */
const danmakuKey = (text: unknown) => String(text == null ? '' : text).replace(/\s+/g, ' ').trim().toLowerCase()

/**
 * 隐藏同屏重复弹幕：与上一条**放出来**的同文弹幕时间差小于一条弹幕的在屏时长，
 * 说明画面上已经有一条了，丢掉后一条；超过这个时长的重复属于不同时段，照常显示。
 * 判定基准必须是上一条保留的，否则连着三条重复会一条压一条往后传，屏上还是叠两条。
 * 入参必须按 time 升序（见 sortByTime）
 */
const dedupeOnScreen = (list: any[], seconds: number): any[] => {
    if (!dedupeEnabled.value || !list.length) return list
    const span = Number(seconds)
    if (!(span > 0)) return list   // 拿不到速度就原样放行，绝不静默清空
    const last: Record<string, number> = Object.create(null)
    const out: any[] = []
    for (const item of list) {
        const key = danmakuKey(item && item.text)
        const time = Number(item && item.time) || 0
        const prev = last[key]
        if (prev !== undefined && time - prev < span) continue
        last[key] = time
        out.push(item)
    }
    return out
}

// 插件建起来之前的速度兜底（构造播放器时已经知道存档里的档位）
let presetSpeed = { speed: 10, sync: false }

/**
 * 一条弹幕从进屏到出屏的秒数，与插件 get speed() 同口径：
 * 开了「同步视频速度」时按播放倍速折算（倍速 2 → 在屏时间减半）。
 * 插件还没建起来时用预设档位兜底，不能退成 0 —— 0 会被当成「不限」
 */
const danmakuOnScreenSeconds = () => {
    const plugin = (art.value?.plugins as any)?.artplayerPluginDanmuku
    const option = plugin?.option
    const speed = typeof option?.speed === 'number' ? option.speed : presetSpeed.speed
    const sync = option ? option.synchronousPlayback : presetSpeed.sync
    const rate = Number(art.value?.playbackRate)
    return sync && rate > 0 ? speed / rate : speed
}

/**
 * 装进插件的队列：先同屏去重，再按密度抽样
 * 顺序不能换 —— 被去重的弹幕不该占密度配额，否则一秒里十条重复会把配额吃光
 */
const danmakuQueue = (list: any[]) => densityFilter(dedupeOnScreen(list, danmakuOnScreenSeconds()))

// 装进插件的那份队列留一份：跳播补场由插件自己按队列还原，改密度/去重时也要拿它重装
let currentQueue: any[] = []

// 上次装载用的在屏秒数：速度档位或播放倍速变了，去重窗口跟着变，得重新装载
let danmakuAppliedSpan = -1

const danmakuPlugin = () => (art.value?.plugins as any)?.artplayerPluginDanmuku

const applyDanmaku = (list: any[]) => {
    const plugin = danmakuPlugin()
    if (!plugin) return
    danmakuAppliedSpan = danmakuOnScreenSeconds()
    currentQueue = danmakuQueue(list)
    // 直接写 option 再 load，不走 config()，免得触发 config 事件又回头进这里
    plugin.option.danmuku = currentQueue
    plugin.load()
}

/**
 * 速度档位/播放倍速变了才重装，没变就不动
 * （重装会重置队列，屏上正在飞的弹幕会消失重来）
 */
const reapplyDanmakuIfSpanChanged = () => {
    if (danmakuAppliedSpan === danmakuOnScreenSeconds()) return
    applyDanmaku(fullDanmaku)
}

const playUrl = (url: string) => {
    if (!art.value || !url) return
    art.value.url = url
    const played = art.value.play() as Promise<void> | void
    if (played && typeof played.catch === 'function') played.catch(() => {})
    const plugin = danmakuPlugin()
    if (plugin) {
        plugin.option.danmuku = []
        plugin.load()
    }
}

const setDanmaku = (list: any[]) => {
    fullDanmaku = sortByTime(Array.isArray(list) ? list : [])
    applyDanmaku(fullDanmaku)
}

const seek = (time: number) => {
    if (!art.value || !Number.isFinite(time)) return
    art.value.currentTime = Math.max(0, time)
}

const switchVideo = (param: { url: string, danmaku: any[] }) => {
    playUrl(param.url)
    setDanmaku(param.danmaku)
}

onMounted(async () => {
    const isMobile = document.documentElement.clientWidth < 768
    const volume = isMobile ? 1 : 0.5
    const fullscreenWeb = isMobile ? false : true

    loadDensityLimit()
    loadDedupe()
    loadLoop()
    fullDanmaku = sortByTime(props.danmaku || [])

    // 默认配置（speed 单位是「一条弹幕横穿屏幕的秒数」，越大越慢；档位只有 20/15/10/5/2）
    const defaultDanmakuOption = {
        speed: 10,
        antiOverlap: true,
        synchronousPlayback: false,
        fontSize: isMobile ? 14 : 25,
        theme: "light",
        margin: isMobile ? [10, '75%'] as [number | `${number}%`, number | `${number}%`] : [10, 10] as [number | `${number}%`, number | `${number}%`],
        modes: [0, 1, 2],
    } as Option

    // 读取已保存的配置
    const savedConfig = loadDanmakuConfig()
    
    // 合并配置：优先使用已保存的配置，其次使用默认配置
    const presetDanmakuOption = {
        ...defaultDanmakuOption,
        ...savedConfig,
    } as Option

    // 去重窗口要在插件建起来之前就能算：构造时的 danmuku 队列已经按它过滤过一遍
    presetSpeed = {
        speed: typeof presetDanmakuOption.speed === 'number' ? presetDanmakuOption.speed : 10,
        sync: !!presetDanmakuOption.synchronousPlayback,
    }
    currentQueue = danmakuQueue(fullDanmaku)
    ;(presetDanmakuOption as any).danmuku = currentQueue

    console.log('使用的弹幕配置:', presetDanmakuOption)

    const plugins: any[] = [
        artplayerPluginDanmuku(presetDanmakuOption),
    ]
    art.value = new Artplayer({
        container: $container.value as HTMLDivElement,
        fullscreen: true,
        fullscreenWeb: fullscreenWeb,
        autoOrientation: true,
        url: props.url,
        setting: true,
        volume: volume,
        flip: true,
        playbackRate: true,
        loop: loopEnabled.value,
        theme: "#e749a0",
        miniProgressBar: true,

        plugins: plugins
    })
    // 监听弹幕配置变化并保存
    art.value?.on('artplayerPluginDanmuku:config', (...args: unknown[]) => {
        const option = args[0] as DanmakuOption
        console.info('弹幕配置变化:', option);
        saveDanmakuConfig(option)
        // 速度档位变了 → 在屏时长变了 → 同屏去重的窗口要重算。
        reapplyDanmakuIfSpanChanged()
    })
    // 倍速变了在屏时长跟着变（开了「同步视频速度」时），去重窗口要重算
    art.value.video.addEventListener('ratechange', reapplyDanmakuIfSpanChanged)
    // 构造时的队列已经按当前档位过滤过，先对齐一次基准，避免首次倍速变更白重装一遍
    danmakuAppliedSpan = danmakuOnScreenSeconds()

    art.value.setting.add({
        html: '弹幕密度',
        tooltip: densityLabel(),
        selector: DENSITY_STEPS.map(v => ({
            html: v ? `${v} 条/秒` : '不限',
            value: v,
            default: v === densityLimit.value,
        })),
        onSelect: (item: any) => {
            densityLimit.value = Number(item.value)
            saveDensityLimit()
            // 重新抽样装载会重置队列，当前屏上的弹幕消失重来（和切换分P同一机制）
            applyDanmaku(fullDanmaku)
            return densityLabel()
        },
    })

    art.value.setting.add({
        html: '隐藏重复弹幕',
        tooltip: dedupeEnabled.value ? '开' : '关',
        selector: [
            { html: '开', value: 1, default: dedupeEnabled.value },
            { html: '关', value: 0, default: !dedupeEnabled.value },
        ],
        onSelect: (item: any) => {
            dedupeEnabled.value = Number(item.value) === 1
            saveDedupe()
            // 同密度一样，重新装载会重置队列，当前屏上的弹幕消失重来
            applyDanmaku(fullDanmaku)
            return dedupeEnabled.value ? '开' : '关'
        },
    })

    art.value.setting.add({
        html: '单集循环',
        tooltip: loopEnabled.value ? '开' : '关',
        selector: [
            { html: '开', value: 1, default: loopEnabled.value },
            { html: '关', value: 0, default: !loopEnabled.value },
        ],
        onSelect: (item: any) => {
            loopEnabled.value = Number(item.value) === 1
            // 循环由 Artplayer 自己在 ended 时 seek(0) + play，读写 option.loop 即可
            art.value!.option.loop = loopEnabled.value
            saveLoop()
            return loopEnabled.value ? '开' : '关'
        },
    })

    emit('ready')
})
onBeforeUnmount(() => {
    art.value?.destroy(false)
})
defineExpose({
    switchVideo,
    playUrl,
    setDanmaku,
    seek,
})
</script>
<style scoped>
.artplayer-app {
    width: 100%;
    height: 600px;
    position: relative;
    overflow: hidden;
}

@media (max-width: 768px) {
    .artplayer-app {
        height: 300px;
    }
}
</style>
