<template>
  <div class="page">
    <h1>Генератор официального письма</h1>

    <form class="form" @submit.prevent="generateDocx" novalidate>
        <div v-if="showValidationSummary" class="alert" role="alert">
          <strong>Исправьте ошибки перед генерацией:</strong>
          <ul>
            <li v-for="(message, key) in validationErrors" :key="key">{{ message }}</li>
          </ul>
        </div>




        <div class="section">
          <h2 class="section-title">Организация</h2>
          <div class="hint">Логотип, название компании и контакты в верхней части документа.</div>

          <label class="field" :class="fieldClass('logo')">
            <span>Логотип</span>
            <input type="file" accept="image/*" @change="onLogoChange" />
            <img v-if="logoPreview" :src="logoPreview" alt="Превью логотипа" class="logo-preview" />
          </label>

          <label class="field" :class="fieldClass('companyName')">
            <span>Название компании <em class="req">*</em></span>
            <input
              v-model="form.companyName"
              type="text"
              placeholder="Например, «Акционерное общество «XXXXXXXXX»»"
              @blur="touchField('companyName')"
            />
            <span v-if="fieldError('companyName')" class="field-error">{{ fieldError('companyName') }}</span>
          </label>

          <div class="row">
            <label class="field" :class="fieldClass('phone')">
              <span>Телефон <em class="req">*</em></span>
              <input
                v-model="form.phone"
                type="text"
                placeholder="Например, +7 (495) 123-44-55"
                @blur="touchField('phone')"
              />
              <span v-if="fieldError('phone')" class="field-error">{{ fieldError('phone') }}</span>
            </label>

            <label class="field" :class="fieldClass('email')">
              <span>Email <em class="req">*</em></span>
              <input
                v-model="form.email"
                type="email"
                placeholder="Например, info@example.ru"
                @blur="touchField('email')"
              />
              <span v-if="fieldError('email')" class="field-error">{{ fieldError('email') }}</span>
            </label>
          </div>
        </div>




        <div class="section">
          <h2 class="section-title">Получатель</h2>
          <div class="hint">Каждая строка — отдельная строка в правом блоке адресата (должность, организация, ФИО).</div>

          <label class="field" :class="fieldClass('recipient')">
            <span>Кому отправляется <em class="req">*</em></span>
            <textarea
              v-model="form.recipient"
              rows="3"
              placeholder="Старосте&#10;ООО &quot;Станкин&quot;&#10;Петрову Петру Викторовичу"
              @blur="touchField('recipient')"
            />
            <span v-if="fieldError('recipient')" class="field-error">{{ fieldError('recipient') }}</span>
          </label>
        </div>




        <div class="section">
          <h2 class="section-title">Текст письма</h2>
          <div class="hint">Тема, обращение, основной текст и перечень приложений в теле письма.</div>

          <label class="field" :class="fieldClass('subject')">
            <span>Тема письма <em class="req">*</em></span>
            <input
              v-model="form.subject"
              type="text"
              placeholder="Например, «Лабораторная работа»"
              @blur="touchField('subject')"
            />
            <span v-if="fieldError('subject')" class="field-error">{{ fieldError('subject') }}</span>
          </label>

          <label class="field" :class="fieldClass('content')">
            <span>Содержание письма <em class="req">*</em></span>
            <textarea
              v-model="form.content"
              rows="4"
              placeholder="Например, «Хочу сдать лабораторные на пятёрку»"
              @blur="touchField('content')"
            />
            <span v-if="fieldError('content')" class="field-error">{{ fieldError('content') }}</span>
          </label>
        </div>




        <div class="section">
          <h2 class="section-title">Отправитель</h2>
          <div class="hint">Должность и ФИО в нижней части письма.</div>

          <div class="row">
            <label class="field" :class="fieldClass('senderRole')">
              <span>Должность <em class="req">*</em></span>
              <input
                v-model="form.senderRole"
                type="text"
                placeholder="Например, «Студент»"
                @blur="touchField('senderRole')"
              />
              <span v-if="fieldError('senderRole')" class="field-error">{{ fieldError('senderRole') }}</span>
            </label>

            <label class="field" :class="fieldClass('fio')">
              <span>ФИО отправителя <em class="req">*</em></span>
              <input
                v-model="form.fio"
                type="text"
                placeholder="Например, «Иванов Иван Иванович»"
                @blur="touchField('fio')"
              />
              <span v-if="fieldError('fio')" class="field-error">{{ fieldError('fio') }}</span>
            </label>
          </div>
        </div>




        <div class="section">
          <h2 class="section-title">Приложения</h2>
          <div class="hint">Необязательно.</div>

          <div
            v-for="(attachment, index) in attachments"
            :key="attachment.id"
            class="attachment-card"
          >
            <div class="attachment-card__header">
              <h3>Приложение {{ index + 1 }}</h3>
              <button
                v-if="attachments.length > 1"
                type="button"
                class="btn-remove"
                @click="removeAttachment(index)"
              >
                Удалить
              </button>
            </div>

            <label class="field">
              <span>Заголовок</span>
              <input v-model="attachment.title" type="text" placeholder="Например, «Причина отмены лабораторной»" />
            </label>

            <label class="field">
              <span>Текст</span>
              <textarea v-model="attachment.text" rows="3" placeholder="Текст без изображений" />
            </label>

            <label class="field">
              <span>Количество листов</span>
              <input v-model.number="attachment.pages" type="number" min="1" placeholder="Например, 3" />
            </label>
          </div>

          <button type="button" class="btn btn-secondary" @click="addAttachment">
            + Добавить приложение
          </button>
        </div>




        <div class="form-actions" style="margin-bottom: 100px;">
          <button type="submit" class="btn btn-primary" :disabled="generating">
            {{ generating ? 'Генерация…' : 'Сгенерировать' }}
          </button>
        </div>

      </form>
  </div>
</template>

<script>
import {
  AlignmentType,
  BorderStyle,
  Document,
  ExternalHyperlink,
  ImageRun,
  PageBreak,
  Packer,
  Paragraph,
  Table,
  TableCell,
  TableRow,
  TextRun,
  WidthType,
} from 'docx'
import { saveAs } from 'file-saver'

const EMAIL_RE = /^[^\s@]+@[^\s@]+\.[^\s@]+$/

let attachmentIdCounter = 1

function createAttachment() {
  return {
    id: attachmentIdCounter++,
    title: '',
    text: '',
    pages: null,
  }
}

export default {
  data() {
    return {
      generating: false,
      submitted: false,
      touched: {},
      validationErrors: {},
      logoFile: null,
      logoPreview: null,
      attachments: [createAttachment()],
      form: {
        fio: '',
        companyName: '',
        phone: '',
        email: '',
        recipient: '',
        subject: '',
        content: '',
        senderRole: '',
      },
    }
  },
  computed: {
    showValidationSummary() {
      return this.submitted && Object.keys(this.validationErrors).length > 0
    },
  },
  methods: {
    touchField(name) {
      this.touched[name] = true
      this.validationErrors = this.validateForm()
    },

    fieldClass(name) {
      return { 'error-input': !!this.fieldError(name) }
    },

    fieldError(name) {
      if (!this.submitted && !this.touched[name]) return ''
      return this.validationErrors[name] || ''
    },

    validateForm() {
      const errors = {}

      if (!this.form.companyName.trim()) {
        errors.companyName = 'Укажите название компании'
      }
      if (!this.form.phone.trim()) {
        errors.phone = 'Укажите телефон'
      }
      if (!this.form.email.trim()) {
        errors.email = 'Укажите email'
      } else if (!EMAIL_RE.test(this.form.email.trim())) {
        errors.email = 'Некорректный формат email'
      }
      if (!this.form.recipient.trim()) {
        errors.recipient = 'Укажите получателя (хотя бы одну строку)'
      }
      if (!this.form.subject.trim()) {
        errors.subject = 'Заполните тему письма'
      }
      if (!this.form.content.trim()) {
        errors.content = 'Заполните содержание письма'
      }
      if (!this.form.senderRole.trim()) {
        errors.senderRole = 'Укажите должность отправителя'
      }
      if (!this.form.fio.trim()) {
        errors.fio = 'Укажите ФИО отправителя'
      }

      return errors
    },

    scrollToFirstError() {
      this.$nextTick(() => {
        const el = document.querySelector('.error-input')
        el?.scrollIntoView({ behavior: 'smooth', block: 'center' })
      })
    },

    addAttachment() {
      this.attachments.push(createAttachment())
    },

    removeAttachment(index) {
      this.attachments.splice(index, 1)
    },

    getValidAttachments() {
      return this.attachments.filter(
        (item) => item.title.trim() || item.text.trim(),
      )
    },

    getAttachmentLabel(index, total) {
      return total === 1 ? 'Приложение' : `Приложение ${index + 1}`
    },

    formatAttachmentListItem(attachment, index) {
      let line = `${index + 1}. ${attachment.title.trim() || 'Без названия'}`
      const pages = Number(attachment.pages)
      if (pages > 0) {
        line += ` на ${pages} л.`
      }
      return line
    },

    textToParagraphs(text, options = {}) {
      const lines = text.split('\n').map((line) => line.trim())
      const nonEmpty = lines.filter(Boolean)
      if (!nonEmpty.length) {
        return [new Paragraph({ children: [new TextRun({ text: '' })] })]
      }
      return nonEmpty.map(
        (line) =>
          new Paragraph({
            alignment: options.alignment ?? AlignmentType.LEFT,
            spacing: options.spacing,
            children: [
              new TextRun({
                text: line,
                size: options.size ?? 22,
                font: 'Times New Roman',
                bold: options.bold,
              }),
            ],
          }),
      )
    },

    buildAttachmentListParagraphs() {
      const valid = this.getValidAttachments()
      if (!valid.length) return []

      const paragraphs = [
        this.leftParagraph('Приложение:', { spacing: { before: 120, after: 80 } }),
      ]

      valid.forEach((attachment, index) => {
        paragraphs.push(
          this.leftParagraph(this.formatAttachmentListItem(attachment, index), {
            spacing: { after: 60 },
          }),
        )
      })

      return paragraphs
    },

    buildAttachmentSections() {
      const valid = this.getValidAttachments()
      if (!valid.length) return []

      const sections = []
      const total = valid.length

      valid.forEach((attachment, index) => {
        const title = attachment.title.trim()
        const text = attachment.text.trim()
        const block = [
          new Paragraph({ children: [new PageBreak()] }),
          this.rightParagraph(this.getAttachmentLabel(index, total), { after: 200 }),
        ]

        if (title) {
          block.push(
            ...this.textToParagraphs(title, {
              alignment: AlignmentType.CENTER,
              bold: true,
              spacing: { after: 200 },
            }),
          )
        }

        if (text) {
          block.push(
            ...this.textToParagraphs(text, {
              spacing: { after: 120 },
            }),
          )
        }

        sections.push(...block)
      })

      return sections
    },

    rightParagraph(text, spacing = {}) {
      return new Paragraph({
        alignment: AlignmentType.RIGHT,
        spacing,
        children: [
          new TextRun({
            text,
            size: 22,
            font: 'Times New Roman',
          }),
        ],
      })
    },

    onLogoChange(event) {
      const file = event.target.files?.[0]
      if (this.logoPreview) {
        URL.revokeObjectURL(this.logoPreview)
      }
      this.logoFile = file || null
      this.logoPreview = file ? URL.createObjectURL(file) : null
    },

    formatDate(date) {
      const day = String(date.getDate()).padStart(2, '0')
      const month = String(date.getMonth() + 1).padStart(2, '0')
      const year = date.getFullYear()
      return `${day}.${month}.${year}`
    },

    getRecipientLines() {
      return this.form.recipient
        .split('\n')
        .map((line) => line.trim())
        .filter(Boolean)
    },

    getSalutationName() {
      const lines = this.getRecipientLines()
      return lines.length ? lines[lines.length - 1] : ''
    },

    getSubjectText() {
      const subject = this.form.subject.trim()
      if (!subject) return ''
      return subject.toLowerCase().startsWith('о ') ? subject : `О ${subject}`
    },

    async readLogoBuffer() {
      if (!this.logoFile) return null

      const buffer = await this.logoFile.arrayBuffer()
      const type = this.getImageType(this.logoFile.type, this.logoFile.name)
      if (!type) {
        alert('Поддерживаются изображения PNG, JPG, GIF и BMP.')
        return null
      }

      return { data: new Uint8Array(buffer), type }
    },

    getImageType(mimeType, fileName) {
      const map = {
        'image/png': 'png',
        'image/jpeg': 'jpg',
        'image/jpg': 'jpg',
        'image/gif': 'gif',
        'image/bmp': 'bmp',
      }
      if (map[mimeType]) return map[mimeType]

      const ext = fileName.split('.').pop()?.toLowerCase()
      if (ext === 'png') return 'png'
      if (ext === 'jpg' || ext === 'jpeg') return 'jpg'
      if (ext === 'gif') return 'gif'
      if (ext === 'bmp') return 'bmp'
      return null
    },

    centeredParagraph(children, spacing = {}) {
      return new Paragraph({
        alignment: AlignmentType.CENTER,
        spacing,
        children,
      })
    },

    centeredTextParagraph(text, spacing = {}) {
      return new Paragraph({
        alignment: AlignmentType.CENTER,
        spacing,
        children: [
          new TextRun({
            text,
            size: 22,
            font: 'Times New Roman',
          }),
        ],
      })
    },

    leftParagraph(text, options = {}) {
      return new Paragraph({
        alignment: AlignmentType.LEFT,
        spacing: options.spacing,
        children: [
          new TextRun({
            text,
            size: options.size ?? 22,
            font: 'Times New Roman',
          }),
        ],
      })
    },

    borderlessTable(rows) {
      const none = { style: BorderStyle.NONE, size: 0, color: 'FFFFFF' }
      return new Table({
        width: { size: 100, type: WidthType.PERCENTAGE },
        borders: {
          top: none,
          bottom: none,
          left: none,
          right: none,
          insideHorizontal: none,
          insideVertical: none,
        },
        rows,
      })
    },

    async buildDocument() {
      const children = []
      const logo = await this.readLogoBuffer()

      if (logo) {
        children.push(
          this.centeredParagraph([
            new ImageRun({
              type: logo.type,
              data: logo.data,
              transformation: { width: 180, height: 110 },
            }),
          ], { after: 120 }),
        )
      }

      children.push(
        this.centeredParagraph([
          new TextRun({
            text: this.form.companyName,
            bold: true,
            size: 24,
            font: 'Times New Roman',
          }),
        ], { after: 80 }),
        this.centeredParagraph([
          new TextRun({
            text: `Телефон ${this.form.phone}`,
            size: 20,
            font: 'Times New Roman',
          }),
        ], { after: 60 }),
        this.centeredParagraph(
          [
            new TextRun({ text: 'E-mail: ', size: 20, font: 'Times New Roman' }),
            new ExternalHyperlink({
              link: `mailto:${this.form.email}`,
              children: [
                new TextRun({
                  text: this.form.email,
                  size: 20,
                  font: 'Times New Roman',
                  color: '0563C1',
                  underline: {},
                }),
              ],
            }),
          ],
          { after: 60 },
        ),
      )

      const today = this.formatDate(new Date())
      const recipientLines = this.getRecipientLines()
      const recipientParagraphs = recipientLines.map(
        (line) =>
          new Paragraph({
            alignment: AlignmentType.RIGHT,
            children: [new TextRun({ text: line, size: 22, font: 'Times New Roman' })],
          }),
      )

      children.push(
        this.borderlessTable([
          new TableRow({
            children: [
              new TableCell({
                width: { size: 50, type: WidthType.PERCENTAGE },
                children: [
                  this.leftParagraph(`От ${today}`, { spacing: { after: 80 } }),
                ],
              }),
              new TableCell({
                width: { size: 50, type: WidthType.PERCENTAGE },
                children: recipientParagraphs.length
                  ? recipientParagraphs
                  : [new Paragraph({ children: [new TextRun({ text: '' })] })],
              }),
            ],
          }),
        ]),
      )

      children.push(
        this.centeredTextParagraph(this.getSubjectText(), {
          before: 240,
          after: 200,
        }),
        new Paragraph({
          alignment: AlignmentType.CENTER,
          spacing: { after: 200 },
          children: [
            new TextRun({
              text: `Уважаемый ${this.getSalutationName()},`,
              size: 22,
              font: 'Times New Roman',
            }),
          ],
        }),
        this.leftParagraph(this.form.content, { spacing: { after: 200 } }),
        ...this.buildAttachmentListParagraphs(),
        this.borderlessTable([
          new TableRow({
            children: [
              new TableCell({
                width: { size: 50, type: WidthType.PERCENTAGE },
                children: [
                  new Paragraph({
                    children: [
                      new TextRun({
                        text: this.form.senderRole,
                        size: 22,
                        font: 'Times New Roman',
                      }),
                    ],
                  }),
                ],
              }),
              new TableCell({
                width: { size: 50, type: WidthType.PERCENTAGE },
                children: [
                  new Paragraph({
                    alignment: AlignmentType.RIGHT,
                    children: [
                      new TextRun({
                        text: this.form.fio,
                        size: 22,
                        font: 'Times New Roman',
                      }),
                    ],
                  }),
                ],
              }),
            ],
          }),
          new TableRow({
            children: [
              new TableCell({
                width: { size: 50, type: WidthType.PERCENTAGE },
                children: [
                  new Paragraph({
                    spacing: { before: 200 },
                    children: [
                      new TextRun({
                        text: 'Подпись _______________________',
                        size: 22,
                        font: 'Times New Roman',
                      }),
                    ],
                  }),
                ],
              }),
              new TableCell({
                width: { size: 50, type: WidthType.PERCENTAGE },
                children: [new Paragraph({ children: [new TextRun({ text: '' })] })],
              }),
            ],
          }),
        ]),
        ...this.buildAttachmentSections(),
      )

      return new Document({
        sections: [{ children }],
      })
    },

    async generateDocx() {
      this.submitted = true
      this.validationErrors = this.validateForm()

      if (Object.keys(this.validationErrors).length) {
        this.scrollToFirstError()
        return
      }

      this.generating = true
      try {
        const doc = await this.buildDocument()
        const blob = await Packer.toBlob(doc)
        const mime =
          'application/vnd.openxmlformats-officedocument.wordprocessingml.document'
        const docBlob = blob.slice(0, blob.size, mime)
        saveAs(docBlob, 'письмо.docx')
      } catch (error) {
        console.error(error)
        alert('Не удалось сформировать документ. Проверьте заполнение полей.')
      } finally {
        this.generating = false
      }
    },
  },
}
</script>

<style>
body {
  margin: 0;
  font-family: 'Montserrat';
  background: #fdfbff;
  color: #1f1a23;
}

.page {
  max-width: 900px;
  margin: 0 auto;
  padding: 16px;
}

h1 {
  margin: 0 0 16px;
  font-size: 24px;
  text-align: center;
  color: #1f1a23;
  font-weight: 600;
}

.section {
  display: grid;
  background: #fff;
  border-radius: 20px;
  padding: 20px;
  margin-bottom: 20px;
  border: 1px solid #e5e7eb;
}

.section-title {
  margin: 0 0 8px;
  font-size: 20px;
  font-weight: 600;
  color: #1f1a23;
}

.hint {
  color: #6b7280;
  font-size: 12px;
  margin-bottom: 10px;
}

label {
  display: block;
  margin-bottom: 10px;
}

.field {
  margin-bottom: 10px;
  display: grid;
  
}

input,
textarea {
  padding: 8px 10px;
  border: 1px solid #cbd5e1;
  border-radius: 8px;
  font: inherit;
}

.row {
  display: flex;
  gap: 12px;
}

.row label {
  flex: 1;
  margin-bottom: 0;
}

.error-input input,
.error-input textarea {
  border-color: #dc2626;
  background: #fef2f2;
}

.field-error {
  margin-top: 4px;
  font-size: 12px;
  color: #dc2626;
  display: block;
}

.req {
  color: #dc2626;
  font-style: normal;
}

.alert {
  background: #fef2f2;
  border: 1px solid #fecaca;
  border-radius: 10px;
  padding: 12px;
  margin-bottom: 12px;
}

.alert ul {
  margin: 8px 0 0 18px;
}

.form-actions {
  margin-top: 10px;
}

.btn {
  padding: 10px 14px;
  border: none;
  border-radius: 10px;
  font: inherit;
  cursor: pointer;
  font-weight: 600;
}

.btn-primary {
  width: 100%;
  background: #900ed1;
  color: #fff;
}

.btn-secondary {
  background: #e5e7eb;
  color: #111;
}

.btn-primary:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.attachment-card {
  padding: 12px;
  margin-bottom: 12px;
  background: #f8fafc;
  border: 1px dashed #cbd5e1;
  border-radius: 10px;
}

.attachment-card__header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 10px;
}

.attachment-card__header h3 {
  margin: 0;
  font-size: 14px;
}

.btn-remove {
  padding: 6px 10px;
  border: 1px solid #dc2626;
  border-radius: 8px;
  background: #fff;
  color: #dc2626;
  cursor: pointer;
  font-weight: 600;
}

.logo-preview {
  max-width: 180px;
  max-height: 110px;
  display: block;
  margin-top: 8px;
  object-fit: contain;
}
</style>
