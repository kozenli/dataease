<script lang="ts" setup>
import icon_info_filled from '@/assets/svg/icon_info_filled.svg'
import icon_deleteTrash_outlined from '@/assets/svg/icon_delete-trash_outlined.svg'
import icon_add_outlined from '@/assets/svg/icon_add_outlined.svg'
import { PropType, reactive } from 'vue'
import { useI18n } from '@/hooks/web/useI18n'
import { TablePivotHiddenColumn, TablePivotHiddenColumnCodition } from '@/models/chart/chart-senior'
import { fieldType } from '@/utils/attr'
import { iconFieldMap } from '@/components/icon-group/field-list'

const { t } = useI18n()
const props = defineProps({
  chart: {
    type: Object as PropType<ChartObj>,
    required: true
  },
  columnList: {
    type: Array<TablePivotHiddenColumn>,
    required: true
  }
})

const emit = defineEmits(['onColumnListChange'])

const textOptions = [
  {
    label: '',
    options: [
      {
        value: 'eq',
        label: t('chart.filter_eq')
      },
      {
        value: 'not_eq',
        label: t('chart.filter_not_eq')
      }
    ]
  },
  {
    label: '',
    options: [
      {
        value: 'like',
        label: t('chart.filter_like')
      },
      {
        value: 'not_like',
        label: t('chart.filter_not_like')
      }
    ]
  },
  {
    label: '',
    options: [
      {
        value: 'null',
        label: t('chart.filter_null')
      },
      {
        value: 'not_null',
        label: t('chart.filter_not_null')
      }
    ]
  }
]

const columnObj: TablePivotHiddenColumn = {
  fieldId: '',
  field: {} as ChartViewField,
  conditions: [] as TablePivotHiddenColumnCodition[][]
}
let conditionsObj = []

const state = reactive({
  columnList: [] as TablePivotHiddenColumn[],
  qFields: [],
  dFields: [],
  fields: []
})

const init = () => {
  const dFields = JSON.parse(JSON.stringify(props.chart.xAxisExt))
  const qFields = JSON.parse(JSON.stringify(props.chart.yAxis))
  state.dFields.splice(0, state.dFields.length, ...dFields)
  state.qFields.splice(0, state.qFields.length, ...qFields)

  conditionsObj = dFields.map(f => {
    return {
      term: '',
      field: f,
      value: ''
    }
  })

  const columnList = JSON.parse(JSON.stringify(props.columnList))
  let change = false
  columnList.forEach(column => {
    // 指标字段
    const fields = state.qFields.filter(field => field.id === column.fieldId)
    if (fields.length < 1) {
      change = true
      column.fieldId = null
      column.field = null
    }
    // 列维度字段
    const newConditions = []
    column.conditions.forEach(conditionList => {
      const newCondition = JSON.parse(JSON.stringify(conditionsObj))
      newConditions.push(newCondition)
      newCondition.forEach((nc, ni) => {
        const ci = conditionList.findIndex(c => c.field?.id == nc.field.id)
        change = ci < 0 || ci !== ni
        if (ci > -1) {
          const c = conditionList[ci]
          nc.term = c.term
          nc.value = c.value
        }
      })
    })
    column.conditions = newConditions
  })
  state.columnList = columnList

  if (change) {
    changeColumnList()
  }
}

const changeColumnList = () => {
  state.columnList.forEach(c => {
    c.field = state.qFields.find(f => f.id == c.fieldId)
  })
  emit('onColumnListChange', state.columnList)
}

const changeColumn = () => {
  changeColumnList()
}

const addColumn = () => {
  const column = JSON.parse(JSON.stringify(columnObj))
  state.columnList.push(column)
  addCondition(column)
}

const removeColumn = index => {
  state.columnList.splice(index, 1)
  changeColumnList()
}
const removeCondition = (column, index) => {
  column.conditions.splice(index, 1)
  changeColumnList()
}
const addCondition = config => {
  const newCondition = JSON.parse(JSON.stringify(conditionsObj))
  config.conditions.push(newCondition)
  changeColumnList()
}

init()
</script>

<template>
  <el-col>
    <div class="tip">
      <Icon name="icon_info_filled" class="icon-style"
        ><icon_info_filled class="svg-icon icon-style"
      /></Icon>
      <span style="padding-left: 10px">{{ t('chart.pivot_hidden_column_tip') }}</span>
    </div>

    <div @keydown.stop @keyup.stop style="max-height: 50vh; overflow-y: auto">
      <div v-for="(column, columnIndex) in state.columnList" :key="columnIndex" class="field-item">
        <el-row style="margin-top: 6px; align-items: center; justify-content: space-between">
          <el-form-item class="form-item">
            <el-select style="width: 181px" v-model="column.fieldId" @change="changeColumn">
              <el-option
                class="series-select-option"
                v-for="fieldOption in state.qFields"
                :key="fieldOption.id"
                :label="fieldOption.chartShowName ? fieldOption.chartShowName : fieldOption.name"
                :value="fieldOption.id"
              >
                <el-icon style="margin-right: 8px">
                  <Icon>
                    <component
                      :class="`field-icon-${
                        fieldType[[2, 3].includes(fieldOption.deType) ? 2 : 0]
                      }`"
                      class="svg-icon"
                      :is="iconFieldMap[fieldType[fieldOption.deType]]"
                    />
                  </Icon>
                </el-icon>
                {{ fieldOption.chartShowName ? fieldOption.chartShowName : fieldOption.name }}
              </el-option>
            </el-select>
          </el-form-item>

          <el-button
            class="circle-button m-icon-btn"
            text
            :style="{ float: 'right' }"
            @click="removeColumn(columnIndex)"
          >
            <el-icon size="20px" style="color: #646a73">
              <Icon name="icon_delete-trash_outlined"
                ><icon_deleteTrash_outlined class="svg-icon"
              /></Icon>
            </el-icon>
          </el-button>
        </el-row>
        <el-row :style="{ paddingBottom: '5px', paddingTop: '5px', marginTop: '5px' }">
          <el-table
            :data="column.conditions"
            style="width: 100%"
            size="small"
            class="table-condition"
            border
          >
            <el-table-column label="#" type="index" width="40" fixed="left" align="center" />
            <el-table-column
              v-for="(dField, dfIndex) in state.dFields"
              :key="dField.id"
              header-align="center"
              min-width="300"
            >
              <template #header>
                <el-icon style="margin-right: 8px">
                  <Icon>
                    <component
                      :class="`field-icon-${fieldType[[2, 3].includes(dField.deType) ? 2 : 0]}`"
                      class="svg-icon"
                      :is="iconFieldMap[fieldType[dField.deType]]"
                    />
                  </Icon>
                </el-icon>
                {{ dField.chartShowName ? dField.chartShowName : dField.name }}
              </template>
              <template #default="{ row }">
                <div style="display: flex">
                  <el-select
                    v-model="row[dfIndex].term"
                    :style="{
                      width: ['null', 'not_null'].includes(row[dfIndex].term) ? '100%' : '110px'
                    }"
                    @change="changeColumnList"
                  >
                    <el-option-group
                      v-for="(group, index) in textOptions"
                      :key="index"
                      :label="group.label"
                    >
                      <el-option
                        v-for="option in group.options"
                        :key="option.value"
                        :label="option.label"
                        :value="option.value"
                      />
                    </el-option-group>
                  </el-select>

                  <el-input
                    v-model="row[dfIndex].value"
                    v-show="!['null', 'not_null'].includes(row[dfIndex].term)"
                    style="flex: 1; margin-left: 5px"
                    :placeholder="t('chart.drag_block_label_value')"
                    @change="changeColumnList"
                  />
                </div>
              </template>
            </el-table-column>
            <el-table-column width="50" fixed="right" align="center">
              <template #header>
                <el-button
                  style="margin-top: 10px"
                  class="circle-button"
                  type="primary"
                  text
                  @click="addCondition(column)"
                >
                  <template #icon>
                    <Icon name="icon_add_outlined"><icon_add_outlined class="svg-icon" /></Icon>
                  </template>
                </el-button>
              </template>
              <template #default="{ index }">
                <el-button
                  class="circle-button m-icon-btn"
                  text
                  @click="removeCondition(column, index)"
                >
                  <el-icon size="20px" style="color: #646a73">
                    <Icon name="icon_delete-trash_outlined"
                      ><icon_deleteTrash_outlined class="svg-icon"
                    /></Icon>
                  </el-icon>
                </el-button>
              </template>
            </el-table-column>
          </el-table>
        </el-row>
      </div>
    </div>

    <el-button
      class="circle-button"
      text
      type="primary"
      style="margin-top: 10px"
      @click="addColumn"
    >
      <template #icon>
        <Icon name="icon_add_outlined"><icon_add_outlined class="svg-icon" /></Icon>
      </template>
      {{ t('chart.pivot_hidden_column_add') }}
    </el-button>
  </el-col>
</template>

<style lang="less" scoped>
.field-item {
  width: 100%;
  border-radius: 4px;
  padding: 10px 16px;
  margin-top: 10px;
  background: #f5f6f7;
}

.line-item {
  width: 100%;
  display: flex;
  justify-content: left;
  align-items: center;
  margin-top: 16px;
}

.form-item {
  height: 28px !important;
  :deep(.el-form-item__label) {
    font-size: 12px;
  }
}

span {
  font-size: 12px;
}

.value-item {
  position: relative;
  display: inline-block;
  width: 100% !important;
}

.between-item {
  position: relative;
  display: inline-block;
  width: 100% !important;
}

.select-item {
  position: relative;
  display: inline-block;
  width: 100% !important;
}

.el-select-dropdown__item {
  padding: 0 20px;
  font-size: 12px;
}

:deep(.color-picker-style) {
  cursor: pointer;
  z-index: 1003;
  height: 32px;
  line-height: 32px;
}
.color-title {
  color: #646a73;
  font-size: 14px;
  font-style: normal;
  font-weight: 400;
  line-height: 22px;
  padding: 0 8px;
}

.tip {
  font-size: 12px;
  background: #d6e2ff;
  border-radius: 4px;
  padding: 10px 20px;
  display: flex;
  align-items: center;
}

:deep(.ed-form-item) {
  margin-bottom: 0 !important;
}

.icon-style {
  width: 14px;
  height: 14px;
  color: var(--ed-color-primary);
}

.m-icon-btn {
  &:hover {
    background: rgba(31, 35, 41, 0.1) !important;
  }
  &:focus {
    background: rgba(31, 35, 41, 0.1) !important;
  }
  &:active {
    background: rgba(31, 35, 41, 0.2) !important;
  }
}

.series-select-option {
  display: flex;
  align-items: center;
  justify-content: flex-start;
  padding: 0 11px;
}

.table-condition {
  width: 100%;

  :deep(.ed-table__empty-text) {
    line-height: unset !important;
    padding-top: unset !important;
  }
}
</style>
