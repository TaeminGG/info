<template>
  <div class="bg-[#F1F1F1] font-[Pretendard] min-h-screen">
<header class="bg-[#FBFBFB] w-full">
    

<div class="flex items-center justify-between h-[96px] max-w-[1920px] mx-auto px-[20px] border-b border-gray-200">
      
      

<div class="flex items-center space-x-[50px]">
        
        

<div class="flex items-center  w-[350px] h-[92px]">
  <img src="/assets/clogo.png" alt="Correlix Logo" class="w-full h-full object-cover">
</div>

        

<div class="flex items-center justify-center space-x-2">
          

<svg class="w-[62px] h-[62px] text-gray-400" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.0" stroke-linecap="round" stroke-linejoin="round">
            <path d="M19 21v-2a4 4 0 0 0-4-4H9a4 4 0 0 0-4 4v2"></path>
            <circle cx="12" cy="7" r="4"></circle>
          </svg>
          <div class="flex flex-col text-xs leading-none">
            

<span class="text-[14px] text-gray-500">@ohnamme</span>
            

<span class="text-[30px] font-normal text-[#000000]">ohnamme</span>
          </div>
        </div>

      </div>

      

<div class="flex items-center space-x-[12px]">
        
        

<div class="header-button hover:bg-gray-50 focus-within:ring-1 focus-within:ring-black/15">
          

<span class="text-lg font-normal text-[#000000]">Search</span>
          


<svg class="w-[34px] h-[34px] text-[#B1B0B0] flex-shrink-0" fill="none" stroke="currentColor" stroke-width="1.5" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
            <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"></path>
          </svg>
        </div>

        

<button class="header-button hover:bg-gray-50 focus:outline-none focus:ring-1 focus:ring-black/15 border-solid">
          

<span class="text-lg font-normal text-[#000000]">Settings</span>
          


<svg class="w-[34px] h-[34px] text-[#B1B0B0] flex-shrink-0" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
            <path d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.82 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.82 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.82-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.82-3.31 2.37-2.37.525.323 1.131.474 1.72.464"/>
            <path d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"/>
          </svg>
        </button>
      </div>

    </div>
  </header>
  
  

<main class="max-w-[1920px] mx-auto px-[130px] pt-[54px] pb-10">
    
    

<h2 class="text-[36px] font-medium mb-[24px]">Accounts Summary</h2>

    

<div class="grid grid-cols-1 sm:grid-cols-3 gap-[12px] mb-[51px]">
      
      


<div class="bg-white border-2 border-black/15 rounded-[11px] px-[31px] pt-[8px] pb-[20px] card-shadow">
        

<p class="relative top-[14px] text-2xl font-medium text-[#636361] mb-4">Daily Active Account.</p>
        

<p class="text-[40px] font-medium text-[#000000]">{{ dailyaac }}</p>
      </div>

      


<div class="bg-white border-2 border-black/15 rounded-[11px] px-[31px] pt-[8px] pb-[20px] card-shadow">
        

<p class="relative top-[14px] text-2xl font-medium text-[#636361] mb-4">Weekly Active Account.</p>
        

<p class="text-[40px] font-medium text-[#000000]">{{ weeklyaac }}</p>
      </div>

      


<div class="bg-white border-2 border-black/15 rounded-[11px] px-[31px] pt-[8px] pb-[20px] card-shadow">
        

<p class="relative top-[14px] text-2xl font-medium text-[#636361] mb-4">Monthly Active Account.</p>
        

<p class="text-[40px] font-medium text-[#000000]">{{ monthlyaac }}</p>
      </div>
    </div>

<div class="bg-white border-2 border-black/15 rounded-[11px] h-[700px] flex justify-center items-center text-gray-400 text-xl card-shadow">
        <div id="chart" ref="chartRef" class="w-full h-full"></div>
    </div>
  </main>


    <!-- <button @click="setMode('daily')">Daily</button>
    <button @click="setMode('weekly')">Weekly</button>
    <button @click="setMode('monthly')">Monthly</button> -->

  </div>
</template>

<script setup>
  //자바스크립트 코드 작성 구간
  import * as echarts from 'echarts'
  import {ref, onMounted, nextTick, onBeforeUnmount} from 'vue'
  import Papa from 'papaparse'

  const chartRef = ref(null)
  let myChart = null
  //차트 옵션
  let option;

  //일,주,월간 이용자 수
  let dailyaac = ref(0);
  let weeklyaac = ref(0);
  let monthlyaac = ref(0);

  //Datazoom 최소, 최댓값 반응형
  let minPrice = ref(0);
  let maxPrice = ref(0);
  let minAccounts = ref(0);
  let maxAccounts = ref(0);

  //정규화 함수
  function normalize(val, min, max){
    if (min==max) return 0
    const n = (val-min)/(max-min)
    return n;
  }

  // 일간, 주간, 월간(미구현) 모드 변경 (보류)
  // //현재 탐색 모드
  // let currentMode = 'daily';
  // function setMode(mode){
  //   if(mode === currentMode)
  //     return;
  //   currentMode = mode;
  //   setRange(mode);
  // }

  // function setRange(mode){
  //   chartData = data.map(d => ({
  //     timestamp: new Date(Number(d.timestamp)).toLocaleDateString(),
  //     marketPrice: parseFloat(d.marketPrice),
  //     activeAccountCount: (parseFloat(d.activeAccountCount)/1000)
  //   }))

  //   if(mode === 'daily'){
  //     chartData = data.map(d => ({
  //       timestamp: new Date(Number(d.timestamp)).toLocaleDateString(),
  //       marketPrice: parseFloat(d.marketPrice).toFixed(2),
  //       activeAccountCount: (parseFloat(d.activeAccountCount)/1000).toFixed(2)
  //     }))
  //   }

  //   if(mode === 'weekly')
  //   {
  //     const chunks = [];
  //     for(let i=0; i<chartData.length; i+=7){
  //       const group = chartData.slice(i, i+7);
  //       const avgPrice = group.reduce((a, c) => a + c.marketPrice, 0) / group.length;
  //       const avgAAC = group.reduce((a, c) => a + c.activeAccountCount, 0) / group.length;
  //       const label = `${group[0].timestamp}~${group.at(-1).timestamp}`;
  //       chunks.push({timestamp: label, marketPrice: avgPrice.toFixed(2), activeAccountCount: avgAAC.toFixed(2)});
  //     }
  //     chartData = chunks;

  //     console.log(chunks);
  //   }

  //   updateChart();
  // }

  function updateChart(){
        option = {
          animaiton: false,
          graphic: {
            type: 'group',
            left: '1%',  // 전체 그룹을 가운데 정렬
            top: '3%',       // 위쪽 여백
            children: [
              {
                type: 'image',
                id: 'logo',
                style: {
                  image: '/assets/hlogo.png',
                  width: 40,
                  height: 40,
                },
                left: 0,
                top: 0
              },
              {
                type: 'text',
                id: 'title',
                left: 45, // 이미지 오른쪽으로 약간 띄움
                top: 3,  // 높이 맞추기 (이미지 높이에 따라 조정)
                style: {
                  text: 'COSMOS',
                  fill: '#000',
                  font: 'bold 40px Pretendard',
                  textAlign: 'left',
                  textVerticalAlign: 'middle'
                }
              }
            ]
          },
          grid:[
            {
              left:'5%',
              right:'5%',
              top:'15%',
              height:'45%',
              zlevel:-2
            },
            {
              show:false,
              borderColor:'rgba(200,200,200,1)',
              left:'5%',
              right:'5%',
              top:'65%',
              height:'20%',
              zlevel:-2
            }
          ],
          tooltip: {
            trigger: 'axis',
            axisPointer:{
              type:'cross'
            },
            backgroundColor: '#FFFFFF',
            textStyle:{
              color:'black'
            },
            borderColor:'rgba(180,180,180,1)',
            formatter: function (params){
              const idx = params[0].dataIndex;
              let date = chartData[idx].timestamp;
              date = date.slice(0,-1)
              let t = `<span style="font-size:16px">${date}</span>`;
              let t2 = ''
              let diff = null
              let curPrice = null
              let prevPrice = null
              if(idx > 0){
                prevPrice = chartData[idx-1].marketPrice;
              }
              else{
                prevPrice = 0
              }

              for(const p of params){
                if(p.seriesName == 'ActiveAccount'){
                  t2 += `${p.seriesName}: <span style="font-weight:bold">${p.value.toFixed(2)}K</span><br>`;
                }
                else if(p.seriesName == 'MarketPrice'){
                  t2 += `${p.seriesName}: <span style="font-weight:bold">${p.value.toFixed(2)}</span><br>`;
                  curPrice = p.value
                }
                else if(p.seriesName == 'MarketPrice(Normalized)'){
                  t2 += `${p.seriesName}: <span style="font-weight:bold">${p.value.toFixed(2)}</span><br>`;
                }
                else if(p.seriesName == 'ActiveAccount(Normalized)'){
                  t2 += `${p.seriesName}: <span style="font-weight:bold">${p.value.toFixed(2)}</span><br>`;
                }
              }

              diff = curPrice - prevPrice;
              if(diff > 0){
                t += `<span style="color:#4E9D70; float:right;"> &#9650;$${diff.toFixed(2)}</span><br>`
              }
              else if(diff < 0){
                t += `<span style="color:#BF5355; float:right;">	&#9660;$${Math.abs(diff).toFixed(2)}</span><br>`
              }
              else{
                t += `0`
              }

              t += t2;
              return t;
            } 
          },
          axisPointer: {
            link: { xAxisIndex: 'all' },
            label: {
              backgroundColor: 'rgba(80, 80, 80, 1)'
            }
          },
          legend:{
            data:['MarketPrice', 'ActiveAccount', 'MarketPrice(Normalized)', 'ActiveAccount(Normalized)'],
            left:'center',
            textStyle:{
              color:'black'
            },
            top:'90%',
            itemGap:50
          },
          xAxis: [
            {
              type: 'category',
              data:chartData.map(d=>d.timestamp.slice(6, -1)),
              axisLabel: {
                color:'gray'
              },
              splitLine:{
                show:false
              },
              axisTick:{
                show:false
              },
              axisLine:{
                show:true
              },
              boundaryGap : false,
              zlevel:-2
            },
            {
              gridIndex:1,
              data:chartData.map(d=>d.timestamp.slice(6,-1)),
              boundaryGap: false,
              axisLine: { onZero: false },
              axisTick: { show: false },
              splitLine: { show: false },
              axisLabel: { 
                show: false
              },
            }
          ],
          yAxis: [
            {
              type:'value',
              position:'left',
              axisLabel: {
                color:'gray'
              },
              splitNumber:5,
              splitLine:{
                lineStyle:{
                  color:'rgba(235, 235, 235,1)'
                }
              },
              min:function(val){
                return val.min;
              },
              zlevel:-2
            },
            {
              gridIndex:1,
              axisLabel: { show: true },
              axisLine: { show: false },
              axisTick: { show: false },
              splitLine: { show: false },
              splitNumber: 1
            }
          ],
          dataZoom:
          {
            type:'inside',
            xAxisIndex:[0,1],
            start:0,
            end:100
          },
          series: [
            {
              type: 'line',
              animation:false,
              name: 'MarketPrice',
              data: chartData.map(d=>d.marketPrice),
              smooth:false,
              lineStyle:{
                color:'#F17C6F'
              },
              itemStyle:{
                color:'#F17C6F'
              },
              showSymbol:false
            },
            {
              type: 'line',
              animation:false,
              name: 'ActiveAccount',
              data: chartData.map(d=>d.activeAccountCount),
              smooth:false,
              lineStyle:{
                color:'#7DCFA0'
              },
              itemStyle:{
                color:'#7DCFA0'
              },
              showSymbol:false
            },
            {
              type:'line',
              name:'MarketPrice(Normalized)',
              animaiton:false,
              data: chartData.map(d=>normalize(parseFloat(d.marketPrice), minPrice.value, maxPrice.value)),
              yAxisIndex: 1,
              xAxisIndex: 1,
              lineStyle:{
                color:'#2D83D9'
              },
              itemStyle:{
                color:'#2D83D9'
              },
              showSymbol:false
            },
            {
              type:'line',
              name:'ActiveAccount(Normalized)',
              animaiton:false,
              data: chartData.map(d=>normalize(parseFloat(d.activeAccountCount), minAccounts.value, maxAccounts.value)),
              yAxisIndex: 1,
              xAxisIndex: 1,
              lineStyle:{
                color:'#FDDE61'
              },
              itemStyle:{
                color:'#FDDE61'
              },
              showSymbol:false
            }
          ]
        }

        option && myChart.setOption(option)
  }

  let data = [];
  let chartData = [];

  onMounted(async() => {
    await nextTick()
    
    //데이터 파일 읽기
    const response = await fetch('/data/cosmos.csv')
    const csvText = await response.text()
    //데이터 파싱
    const parsed = Papa.parse(csvText, {header: true, skipEmptyLines: true})
    data = parsed.data
    //데이터 순서 반전
    data = data.reverse()

    chartData = data.map(d => ({
      timestamp: new Date(Number(d.timestamp)).toLocaleDateString(),
      marketPrice: parseFloat(d.marketPrice),
      activeAccountCount: parseFloat(d.activeAccountCount/1000)
    }))
    
    //일,주,월간 이용자 확인
    dailyaac.value = (chartData.at(-1).activeAccountCount*1000).toLocaleString();
    
    const weeksliced = chartData.slice(-7);
    weeklyaac.value = weeksliced.reduce((a,c ) => a + c.activeAccountCount*1000, 0).toLocaleString()

    const monsliced = chartData.slice(-30);
    monthlyaac.value = monsliced.reduce((a, c) => a + c.activeAccountCount*1000, 0).toLocaleString();

    minPrice.value = Math.min(...chartData.map(d => d.marketPrice))
    maxPrice.value = Math.max(...chartData.map(d => d.marketPrice))
    minAccounts.value = Math.min(...chartData.map(d => d.activeAccountCount))
    maxAccounts.value = Math.max(...chartData.map(d => d.activeAccountCount))

    myChart = echarts.init(chartRef.value)

    myChart.on('dataZoom', (params) => {
      const zoom = params.batch ? params.batch[0] : params
      const start = zoom.start ?? 0
      const end = zoom.end ?? 100
      const total = chartData.length
      const startIdx = Math.floor((start / 100) * total)
      const endIdx = Math.ceil((end / 100) * total)

      const visibleData = chartData.slice(startIdx, endIdx)
      minPrice.value = Math.min(...visibleData.map(d => d.marketPrice))
      maxPrice.value = Math.max(...visibleData.map(d => d.marketPrice))
      
      minAccounts.value = Math.min(...visibleData.map(d => d.activeAccountCount)),
      maxAccounts.value = Math.max(...visibleData.map(d => d.activeAccountCount))
      
      myChart.setOption({
        series: [
          {
            name: 'MarketPrice(Normalized)',
            data: chartData.map(d => normalize(d.marketPrice, minPrice.value, maxPrice.value))
          },
          {
            name: 'ActiveAccount(Normalized)',
            data: chartData.map(d => normalize(d.activeAccountCount, minAccounts.value, maxAccounts.value))
          }
        ]
      })

      console.log(minPrice.value, maxPrice.value, minAccounts.value, maxAccounts.value)
    })

    window.addEventListener('resize', () => {
      if (myChart) myChart.resize()
    })

    updateChart();
    
  })

  onBeforeUnmount(() => {
  if (myChart) {
    myChart.dispose()
    myChart = null
  }
  window.removeEventListener('resize', () => {
    if (myChart) myChart.resize()
  })
})
      
</script>