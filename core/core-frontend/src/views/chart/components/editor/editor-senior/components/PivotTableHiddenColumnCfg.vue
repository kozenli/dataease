<script lang="ts" setup>
import icon_edit_outlined from '@/assets/svg/icon_edit_outlined.svg'
import { PropType, reactive, watch } from 'vue'
import { useI18n } from '@/hooks/web/useI18n'
import { TablePivotHiddenColumn, TablePivotHiddenColumnCfg } from '@/models/chart/chart-senior'
import { fieldType } from '@/utils/attr'
import { iconFieldMap } from '@/components/icon-group/field-list'
import PivotTableHiddenColumnEdit from './dialog/PivotTableHiddenColumnEdit.vue'
import { ElMessage } from 'element-plus-secondary'
const { t } = useI18n()

const props = defineProps({
  chart: {
    type: Object as PropType<ChartObj>,
    required: true
  },
  themes: {
    type: String as PropType<EditorTheme>,
    default: 'dark'
  }
})
const emit = defineEmits(['onPivotTableHiddenColumnCfgChange'])

const state = reactive({
  configForm: { enable: true, columns: [] } as TablePivotHiddenColumnCfg,
  editDialog: false,
  editColumnList: []
})

const init = () => {
  const chart = props.chart
  if (chart.senior && chart.senior.pivotTableHiddenColumnCfg) {
    state.configForm = JSON.parse(JSON.stringify(chart.senior.pivotTableHiddenColumnCfg))
    if (!state.configForm.columns) {
      state.configForm.columns = []
    }
  }
  console.log('PivotTableHiddenColumnCfg#init.state', JSON.stringify(state))
}
watch(
  () => props.chart.senior.pivotTableHiddenColumnCfg,
  () => {
    init()
  },
  { deep: true }
)

const changePivotTableHiddenColumnCfg = () => {
  emit('onPivotTableHiddenColumnCfgChange', state.configForm)
}

const changeColumnList = columnList => {
  console.log('changeColumnList:', columnList)
  state.editColumnList = columnList
}

const edit = () => {
  state.editDialog = true
}
const closeEditDialog = () => {
  state.editDialog = false
}
const confirmColumnList = () => {
  const editColumnList = state.editColumnList
  for (let i = 0; i < editColumnList.length; ++i) {
    const column = editColumnList[i] as TablePivotHiddenColumn
    if (!column.fieldId) {
      ElMessage.error(t('chart.field_can_not_empty'))
      return
    }
    if (!column.conditions || column.conditions.length < 1) {
      ElMessage.error(t('chart.conditions_can_not_empty'))
      return
    }

    for (let j = 0; j < column.conditions.length; ++j) {
      const conditions = column.conditions[j]
      for (let k = 0; k < conditions.length; ++k) {
        const condition = conditions[k]
        if (!condition.term) {
          ElMessage.error(t('chart.exp_can_not_empty'))
          return
        }
        if (!['null', 'not_null'].includes(condition.term) && !condition.value) {
          ElMessage.error(t('chart.value_can_not_empty'))
          return
        }
      }
    }
  }

  state.configForm.columns = JSON.parse(JSON.stringify(editColumnList))
  changePivotTableHiddenColumnCfg()
  closeEditDialog()
}

init()
</script>

<template>
  <div @keydown.stop @keyup.stop style="width: 100%; margin-bottom: 16px">
    <el-col>
      <el-col>
        <div class="inner-container">
          <span class="label" :class="'label-' + props.themes">{{
            t('chart.pivot_hidden_column_setting')
          }}</span>
          <span class="right-btns">
            <span
              class="set-text-info"
              :class="{ 'set-text-info-dark': themes === 'dark' }"
              v-if="state.configForm?.columns?.length > 0"
            >
              {{ t('visualization.already_setting') }}
            </span>
            <el-button
              :title="t('chart.edit')"
              :class="'label-' + props.themes"
              :style="{ width: '24px', marginLeft: '6px' }"
              :disabled="!state.configForm.enable"
              class="circle-button"
              text
              size="small"
              @click="edit"
            >
              <template #icon>
                <el-icon size="14px">
                  <Icon name="icon_edit_outlined"><icon_edit_outlined class="svg-icon" /></Icon>
                </el-icon>
              </template>
            </el-button>
          </span>
        </div>

        <div
          class="threshold-container"
          :class="{ 'threshold-container-dark': themes === 'dark' }"
          v-if="state.configForm.columns.length > 0"
        >
          <el-row
            v-for="(column, columnIndex) in state.configForm.columns"
            :key="columnIndex"
            style="flex-direction: row"
          >
            <div
              class="field-style"
              :class="{ 'field-style-dark': themes === 'dark' }"
              style="flex: 1"
            >
              <el-icon>
                <Icon :className="`field-icon-${fieldType[column.field.deType]}`">
                  <component
                    class="svg-icon"
                    :class="`field-icon-${fieldType[column.field.deType]}`"
                    :is="iconFieldMap[fieldType[column.field.deType]]"
                  ></component>
                </Icon>
              </el-icon>
              <span :title="column.field.name" class="field-text">{{
                column.field.chartShowName ? column.field.chartShowName : column.field.name
              }}</span>
            </div>
            <div
              class="field-style"
              :class="{ 'field-style-dark': themes === 'dark' }"
              style="padding-right: 5px"
            >
              <span class="field-text">{{ column.conditions.length }}</span>
            </div>
          </el-row>
        </div>
      </el-col>
    </el-col>

    <!-- 编辑对话框 -->
    <el-dialog
      v-if="state.editDialog"
      v-model="state.editDialog"
      :title="t('chart.pivot_hidden_column_setting')"
      :visible="state.editDialog"
      width="1050px"
      class="dialog-css"
      append-to-body
    >
      <pivot-table-hidden-column-edit
        :chart="chart"
        :column-list="state.configForm.columns"
        @onColumnListChange="changeColumnList"
      />
      <template #footer>
        <div class="dialog-footer">
          <el-button @click="closeEditDialog">{{ t('chart.cancel') }}</el-button>
          <el-button type="primary" @click="confirmColumnList">{{ t('chart.confirm') }}</el-button>
        </div>
      </template>
    </el-dialog>
  </div>
</template>

<style lang="less" scoped>
.shape-item {
  padding: 6px;
  border: none;
  width: 100%;
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.form-item-slider :deep(.el-form-item__label) {
  font-size: 12px;
  line-height: 38px;
}
.form-item :deep(.el-form-item__label) {
  font-size: 12px;
}
.el-select-dropdown__item {
  padding: 0 20px;
}
span {
  font-size: 12px;
}
.el-form-item {
  margin-bottom: 6px;
}

.switch-style {
  position: absolute;
  right: 10px;
  margin-top: -4px;
}
.color-picker-style {
  cursor: pointer;
  z-index: 1003;
}

.dialog-css :deep(.el-dialog__title) {
  font-size: 14px;
}

.dialog-css :deep(.el-dialog__header) {
  padding: 20px 20px 0;
}

.dialog-css :deep(.el-dialog__body) {
  padding: 10px 20px 20px;
}

.field-text {
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  color: #8492a6;
  font-size: 12px;
}

.label-dark {
  color: #a6a6a6;
}

.inner-container {
  display: flex;
  align-items: center;
  flex-direction: row;
  justify-content: space-between;

  .label {
    cursor: default;
    color: #646a73;
    font-size: 12px;
    font-style: normal;
    font-weight: 400;
    line-height: 20px;
  }

  .right-btns {
    display: flex;
    align-items: center;
    flex-direction: row;
  }

  .set-text-info {
    cursor: default;
    padding: 1.5px 4px;
    border-radius: 2px;
    background: rgba(31, 35, 41, 0.1);

    color: #646a73;

    font-size: 10px;
    font-style: normal;
    font-weight: 500;
    line-height: 13px;

    &.set-text-info-dark {
      color: #a6a6a6;
      background: rgba(235, 235, 235, 0.1);
    }
  }
}

.line-style {
  width: 100%;
  font-weight: 400;
  padding: 4px 8px;
  display: flex;
  flex-direction: row;
  align-items: center;
  flex-wrap: nowrap;
  :nth-child(1) {
    width: 48px;
  }
  :nth-child(2) {
    width: 40px !important;
  }
  :nth-child(3) {
    width: 30px !important;
  }
  &:deep(span) {
    white-space: nowrap;
    text-overflow: ellipsis;
    overflow: hidden;
    cursor: default;
    display: block;
  }
}

.threshold-container {
  border-radius: 4px;
  border: 1px solid #dee0e3;

  margin-top: 8px;

  max-height: 500px;
  overflow-y: auto;

  .color-div {
    margin-right: 8px;
    width: 14px;
    height: 14px;
    border: solid 1px #e1e4e8;
    border-radius: 2px;

    &:last-child {
      margin-right: unset;
    }

    &.color-div-dark {
      border-color: rgba(255, 255, 255, 0.15);
    }
  }

  &.threshold-container-dark {
    border-color: rgba(255, 255, 255, 0.15);
  }

  .field-style {
    display: flex;
    align-items: center;
    justify-content: flex-start;
    background: #f5f6f7;
    &.field-style-dark {
      background: #1a1a1a;
      :deep(.field-text) {
        color: #a6a6a6;
      }
    }
  }
}
.label-dark {
  font-family: var(--de-custom_font, 'PingFang');
  font-style: normal;
  font-weight: 400;
  line-height: 20px;
  color: #a6a6a6 !important;
  &.ed-button {
    color: var(--ed-color-primary) !important;
  }
  &.is-disabled {
    color: #5f5f5f !important;
  }
}

.pic-group-main {
  margin-right: 8px;
  width: 24px;
  height: 24px;
  border: solid 1px #e1e4e8;
  border-radius: 2px;
}
.pic-group-img {
  width: 100% !important;
  height: 100% !important;
}
</style>
