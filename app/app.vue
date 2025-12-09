<template>
  <div class="h-full">
    <div class="bg-slate-600 flex flex-col p-2 justify-between sticky w-full top-0">
      <div class="flex gap-2"> 
        <div>
          Logs viewer
        </div>
        <div>
          <div class="bg-amber-400 py-1 px-2 rounded text-xs font-semibold text-slate-600 hover:text-slate-700 hover:bg-amber-300 cursor-pointer" @click="logsUploadClick">UPLOAD LOGS</div>
        </div>
      </div>
      <div class="">
         <div class="flex">
          
          <div v-for="level in allLevels" :key="level" class="cursor-pointer mr-1" @click="filterLevel(level)">
            <span :class="levelColor(level, !selectedLevels.includes(level))">{{ level }}</span>
          </div>
        </div>
        <div class="flex flex-wrap mt-2">
          <div v-for="(logger, index) in allLoggers" :key="logger" class="cursor-pointer mr-1" @click="filterLogger(logger)">
            <span :class="indexColor(index, !selectedLoggers.includes(logger))">{{ logger }}</span>
          </div>
        </div>
        

       
      </div>

    </div>
    <div class="flex flex-col px-2">
      <div v-for="log in filteredLogs" :key="log.id" class="flex odd:bg-zinc-700">
        <div class="bg-stone-600 px-1 mr-1">{{ log.ID }}</div>
        <div class="mr-1 whitespace-nowrap">{{ new Date(log.DateTime).toLocaleString() }}. {{ new Date(log.DateTime).getMilliseconds() }}</div>
        <div :class="levelColor(log.LogData.level)" class="cursor-pointer mr-1" @click="filterLevel(log.LogData.level)">{{ log.LogData.level }}</div>
        <div class=" cursor-pointer mr-1 text-teal-500 hover:text-teal-400 whitespace-nowrap" @click="filterLogger(log.LogData.logger)" >{{ log.LogData.logger }}</div>
        <div class="text-red-500 mr-1" v-if="log.LogData.nodeID"> {{ log.LogData.nodeID}} </div>
        <div class="mr-1">{{ log.LogData.message }}</div>
        <div v-if="log.LogData.error" class="mr-1">[ {{ log.LogData.error }} ]</div>
        
      </div>
    </div>
  </div>
  
</template>

<script setup>
import { ref, onMounted, computed } from 'vue'

const logsData = {default:[]}

const selectedLevels = ref([])
const selectedLoggers = ref([])

const allLevels = ref([])
const allLoggers = ref([])

const logs = ref(logsData.default)
const filteredLogs = computed(() => {
  return logs.value.filter(log => {
    let level = log.LogData.Level
    if (level == '') level = 'other'
    return selectedLevels.value.includes(log.LogData.level)
  }).filter(log => {
    return selectedLoggers.value.includes(log.LogData.logger)
  })
})

const filterLevel = (level) => {
  level = level.toLowerCase()
  if (selectedLevels.value.includes(level)) {
    selectedLevels.value = selectedLevels.value.filter(l => l !== level)
  } else {
    selectedLevels.value.push(level)
  }
}

const filterLogger = (logger) => {
  if (selectedLoggers.value.includes(logger)) {
    selectedLoggers.value = selectedLoggers.value.filter(l => l !== logger)
  } else {
    selectedLoggers.value.push(logger)
  }
}

const levelColor = (level, disabled) => {
  if (!level) level = ''
  level = level.toUpperCase()
  let color = 'text-gray-500 hover:text-gray-400'
  switch (level) {
    case 'INFO':
     color = 'text-green-500 hover:text-green-400'
     break;
    case 'ERROR':
     color = 'text-red-500 hover:text-red-400'
     break;
    case 'DEBUG':
     color = 'text-blue-500 hover:text-blue-400'
     break
    case 'WARN':
     color = 'text-yellow-500 hover:text-yellow-400'
    break
    default:
     color = 'text-gray-500 hover:text-gray-400'
  }

  if (disabled) {
    color += ' opacity-80 line-through'
  }

  return color 
}

const indexColor = (index, disabled) => {
  const colors = [
    'text-purple-500 hover:text-purple-400',
    'text-pink-500 hover:text-pink-400',
    'text-teal-500 hover:text-teal-400',
    'text-amber-500 hover:text-amber-400',
    'text-cyan-500 hover:text-cyan-400',
  ]
  let color =  colors[index % colors.length]
  if (disabled) {
    color += ' opacity-80 line-through'
  }
  return color
}






const logsUploadClick = () => {
  const input = document.createElement('input')
  input.type = 'file'
  input.onchange = (e) => {
    const file = e.target.files[0]
    const reader = new FileReader()
    reader.onload = (e) => {
      parseLogFile(e.target.result)
      //logs.value = JSON.parse(e.target.result)
    }
    reader.readAsText(file)
  }
  input.click()
}

const parseLogFile = (fileData) => {
  let logLevels = []
  let loggers = []
  let lines = fileData.trim().split('\n')
  let counter = 0
  for (let line of lines) {
    counter++
    try{
      let lineData = parseLine(line, counter)
      if (lineData.ID != counter) {
        console.log('Error parsing line', counter, line)
        continue
      }
      logs.value.push(lineData)

      if (!logLevels.includes(lineData.LogData.level)) {
        logLevels.push(lineData.LogData.level)
      }
      if (!loggers.includes(lineData.LogData.logger)) {
        loggers.push(lineData.LogData.logger)
      }

    } catch (e) {
      console.log('Error parsing line', counter, line)
    }
  }

  allLevels.value = logLevels
  allLoggers.value = JSON.parse(JSON.stringify(loggers))
  selectedLevels.value = logLevels
  selectedLoggers.value = loggers

}

const parseLine = (line, id) => {
  let lineData = {
      ID: id,
  };

  // Parse date time
  let dateTimeIndex = line.indexOf("[")   
  if (dateTimeIndex === -1) {
      console.log("Error parsing line: ", line);
      return {};
  }
  let dateTimeStr = line.substring(0, dateTimeIndex).trim();
  let dateTime = new Date(dateTimeStr);
  if (isNaN(dateTime)) {
      console.log("Error parsing date time: ", dateTimeStr);
  }
  lineData.DateTime = dateTime;

  let newLine = line.substring(dateTimeIndex + 1)
  let system = newLine.split(']')[0]
  if (system) {
    lineData.System = system
  }

  newLine = newLine.replace(system + ']:', '')


  // Parse log data
  let logData;
  try {
      logData = JSON.parse(newLine);
      lineData.DateTime = new Date(logData.time);
      
  } catch (e) {
      // Probably only string message
      logData = { message: newLine };
  }
  if (!logData.level) {
      logData.level = "other";
  }
  if (!logData.logger) {
      logData.logger = "default";
  }
  lineData.LogData = logData;

  return lineData;
}
</script>