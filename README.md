# BTC Trading Signals UI

实时BTC价格监测仪表板，带技术指标和交易信号分析。

## 功能特性

- 📊 实时BTC价格监控
- 📈 技术指标 (RSI, MACD, EMA, 布林带)
- 🔔 价格提醒
- 🌙 深色/浅色主题
- 📱 响应式设计

## 启动命令

```bash
# 安装依赖
npm install

# 开发模式 (热重载)
npm run dev

# 生产构建
npm run build

# 生产模式启动
npm start
```

## 环境

- Node.js 18+
- Next.js 16
- React 19

## 默认端口

- 开发: http://localhost:3000
- 生产: http://localhost:3000

## API

仪表板从以下服务获取数据:
- Binance API (价格数据)
- 本地信号服务 (交易信号)

## License

MIT
