<template lang="pug">
  .upload-app#uploadApp
    a.btn.btn-sm.btn-info.btn-new-session(
      v-if='!showLogin',
      @click='newSession()',
      @keydown.enter.prevent='newSession()',
      @keydown.space.prevent='newSession()',
      :title='$root.lang.newUpload',
      tabindex="-1",
      role="button"
    )
      icon.fa-fw(name="cloud-upload-alt")
      span.hidden-xs  {{ $root.lang.newUpload }}
    .alert.alert-danger(v-show="error")
      strong
        icon.fa-fw(name="exclamation-triangle")
        |  {{ error }}
    form.well.upload-uploadPassword(v-if='showLogin', @submit.prevent='setUploadPass()')
      h3 {{ $root.lang.uploadPassword }}
      .form-group
        input.form-control(type='password', v-model='uploadPassword', autofocus)
      p.text-danger(v-show='uploadPasswordWrong')
        strong {{ $root.lang.accessDenied }}
      |
      button.uploadPass.btn.btn-primary(:disabled='uploadPassword.length<1', type="submit")
        icon.fa-fw(name="key")
        |  {{ $root.lang.login }}
    div(v-else-if="$root.configFetched")
      .well(v-show="state === 'uploaded'")
        .pull-right.btn-group.upload-success-btns
          a.btn.btn-primary(
            v-if="!disableQrCode",
            @click.prevent="showQrCode",
            @keydown.enter.prevent="showQrCode",
            @keydown.space.prevent="showQrCode",
            href="#",
            :title="$root.lang.showQrCode",
            tabindex="0",
            role="button"
          )
            icon.fa-fw(name="qrcode")
            | QR-Code
          a.btn.btn-primary(
            :href="mailLnk",
            :title="$root.lang.sendViaMail",
            tabindex="0"
          )
            icon.fa-fw(name="envelope")
            |  {{ $root.lang.email }}
          clipboard.btn.btn-primary(
            :value='shareUrl',
            :title="$root.lang.copyToClipboard",
            tabindex="0"
          )
        h3.text-success
          icon.fa-fw(name="check")
          |  {{ $root.lang.uploadCompleted }}
        div.share-link
          span.title {{ $root.lang.downloadLink }}:
          |
          a(:href='shareUrl') {{ shareUrl }}
      .panel.panel-default.recent-uploads
        .panel-heading
          strong {{ ($root.lang && $root.lang.recentUploads) || 'Recent uploads' }}
          button.btn.btn-xs.btn-link.pull-right(type='button', @click='clearRecentUploads', v-if='recentUploads.length')
            | {{ ($root.lang && $root.lang.clearAll) || 'clear all' }}
        .panel-body
          p.text-muted(v-if='!recentUploads.length')
            | {{ ($root.lang && $root.lang.noRecentUploads) || 'No recent uploads yet. Upload files once and they will appear here.' }}
          .recent-upload-grid(v-else)
            .recent-upload-card(v-for='item in recentUploads', :key='item.sid')
              .recent-upload-title
                strong {{ item.name || item.sid }}
              .recent-upload-meta
                span {{ formatDateTime(item.createdAt) }}
              .recent-upload-meta(v-if='item.fileCount')
                span {{ item.fileCount }} {{ item.fileCount === 1 ? 'file' : 'files' }}
              .recent-upload-meta(v-if='item.totalBytes')
                span {{ humanFileSize(item.totalBytes) }}
              .recent-upload-actions
                a.btn.btn-xs.btn-primary(:href='item.url', target='_blank', rel='noopener')
                  | {{ ($root.lang && $root.lang.open) || 'open' }}
                button.btn.btn-xs.btn-default(type='button', @click='copyRecentLink(item.url)')
                  | {{ ($root.lang && $root.lang.copyToClipboard) || 'copy' }}
                button.btn.btn-xs.btn-link(type='button', @click='removeRecentUpload(item.sid)')
                  | {{ ($root.lang && $root.lang.remove) || 'remove' }}
      .row.overall-process(v-show="state === 'uploading'")
        .col-xs-12
          icon.pull-left(name="spinner", scale="2", spin="", style="margin-right: 10px")
          .progress
            .progress-bar.progress-bar-success.progress-bar-striped.active(:style="{width: percentUploaded+'%'}")
              span(v-show='percentUploaded>8') {{ percentUploaded }}%
              span(v-show='percentUploaded>15' style="margin-left: 10px") ({{ humanFileSize(bytesUploaded) }} / {{ humanFileSize(bucketSize) }})
      .row
        .col-sm-7
          files
        .col-sm-5
          settings
          .text-right(v-show='showUploadBtn')
            button#uploadBtn.btn.btn-lg.btn-success(@click="$store.dispatch('upload/upload')")
              icon.fa-fw(name="upload")
              |  {{ $root.lang.upload }}
          .text-right(v-show="state === 'uploadError'")
            button#uploadRetryBtn.btn.btn-lg.btn-success(@click="$store.dispatch('upload/upload')")
              icon.fa-fw(name="upload")
              |  {{ $root.lang.retry }}
</template>

<script type="text/babel">
  import { Encoder, Byte } from "@nuintun/qrcode";
  import { mapState, mapGetters } from 'vuex';

  import Settings from './Upload/Settings.vue';
  import Files from './Upload/Files.vue';
  import Clipboard from './common/Clipboard.vue'
  import 'vue-awesome/icons/cloud-upload-alt';
  import 'vue-awesome/icons/upload';
  import 'vue-awesome/icons/check';
  import 'vue-awesome/icons/spinner';
  import 'vue-awesome/icons/envelope';
  import 'vue-awesome/icons/qrcode';
  import 'vue-awesome/icons/exclamation-triangle';
  import { humanFileSize } from "./Upload/store/upload";


  export default {
    name: 'Upload',
    components: {
      Settings,
      Files,
      Clipboard,
    },

    data() {
      return {
        uploadPassword: '',
        uploadPasswordWrong: null,
        recentUploads: [],
      }
    },

    computed: {
      ...mapState(['state']),
      ...mapState('config', ['uploadPassRequired', 'uploadPass', 'requireBucketPassword', 'disableQrCode']),
      ...mapState('upload', ['sid', 'files', 'password']),
      ...mapGetters(['error', 'disabled']),
      ...mapGetters('upload', ['percentUploaded', 'shareUrl', 'bucketSize', 'bytesUploaded']),
      mailLnk: function() {
        return this.$store.state.config
          && this.$store.state.config.mailTemplate
          && this.$store.state.config.mailTemplate.replace('%%URL%%', this.shareUrl);
      },
      showLogin() {
        return this.uploadPassRequired && this.uploadPasswordWrong !== false;
      },
      showUploadBtn() {
        return this.files.length
          && !this.disabled
          && (this.requireBucketPassword && this.password || !this.requireBucketPassword)
      }
    },

    watch: {
      state: function(val, oldVal) {
        if (val === 'uploaded' || val === 'uploadError') {
          const el = document.getElementById('uploadApp');
          if (!el || !el.scrollIntoView) return;
          el.scrollIntoView(true);
        }
        if (val === 'uploaded' && oldVal !== 'uploaded') {
          this.rememberCurrentUpload();
        }
      }
    },

    created() {
      this.loadRecentUploads();
    },

    methods: {
      historyKey() {
        return 'safetransfer.recentUploads';
      },
      loadRecentUploads() {
        try {
          const raw = localStorage.getItem(this.historyKey());
          const parsed = raw ? JSON.parse(raw) : [];
          this.recentUploads = Array.isArray(parsed) ? parsed : [];
        } catch (e) {
          this.recentUploads = [];
        }
      },
      persistRecentUploads() {
        try {
          localStorage.setItem(this.historyKey(), JSON.stringify(this.recentUploads));
        } catch (e) {
          // ignore localStorage write failures (private mode/quota)
        }
      },
      rememberCurrentUpload() {
        const fileCount = this.files.length;
        const totalBytes = this.files.reduce((sum, f) => sum + ((f && f._File && f._File.size) || 0), 0);
        const entry = {
          sid: this.sid,
          url: this.shareUrl,
          createdAt: Date.now(),
          fileCount,
          totalBytes,
          name: fileCount === 1 && this.files[0] ? this.files[0].name : this.sid,
        };
        this.recentUploads = [entry].concat(this.recentUploads.filter(item => item.sid !== this.sid)).slice(0, 18);
        this.persistRecentUploads();
      },
      removeRecentUpload(sid) {
        this.recentUploads = this.recentUploads.filter(item => item.sid !== sid);
        this.persistRecentUploads();
      },
      clearRecentUploads() {
        this.recentUploads = [];
        this.persistRecentUploads();
      },
      formatDateTime(ts) {
        if (!ts) return '';
        try {
          return new Date(ts).toLocaleString();
        } catch (e) {
          return '';
        }
      },
      async copyRecentLink(url) {
        try {
          if (navigator && navigator.clipboard && navigator.clipboard.writeText) {
            await navigator.clipboard.writeText(url);
            return;
          }
        } catch (e) {}
        window.prompt('Copy link:', url);
      },
      newSession() {
        if (!confirm(this.$root.lang.createNewUploadSession)) return;
        document.location.reload();
      },
      async setUploadPass() {
        try {
          this.$store.commit('config/SET', {uploadPass: this.uploadPassword});
          await this.$store.dispatch('config/fetch');
          this.uploadPasswordWrong = false;
        } catch(e) {
          if(e.code === 'PWDREQ') {
            this.uploadPassword = '';
            this.uploadPasswordWrong = true;
          } else {
            console.error(e);
          }
        }
      },
      showQrCode() {
        const qrcode = new Encoder({level: 'H'}).encode(new Byte(this.shareUrl));
        const imgSrc = qrcode.toDataURL(7, 10);
        const data = imgSrc.substr(imgSrc.indexOf(',') + 1);
        const byteCharacters = atob(data);
        const byteNumbers = new Array(byteCharacters.length);
        for (let i = 0; i < byteCharacters.length; i++) {
          byteNumbers[i] = byteCharacters.charCodeAt(i);
        }
        const byteArray = new Uint8Array(byteNumbers);
        const file = new Blob([byteArray], { type: 'image/gif;base64' });
        window.open(URL.createObjectURL(file));
      },
      humanFileSize
    }

  }
</script>

<style>
  .recent-uploads {
    margin-top: 15px;
  }

  .recent-upload-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
    gap: 12px;
  }

  .recent-upload-card {
    border: 1px solid #d9e0e6;
    border-radius: 8px;
    padding: 10px;
    background: #fbfdff;
  }

  .recent-upload-title {
    margin-bottom: 6px;
    word-break: break-word;
  }

  .recent-upload-meta {
    color: #666;
    font-size: 12px;
    margin-bottom: 4px;
  }

  .recent-upload-actions {
    display: flex;
    gap: 8px;
    margin-top: 8px;
    align-items: center;
    flex-wrap: wrap;
  }

  @media all and (max-width: 500px) {
    .well {
      padding: 19px 8px;
    }
    .upload-success-btns {
      width: 100%;
      margin-bottom: 10px;
    }

    .upload-success-btns .btn {
      padding: 7px 5px;
      font-size: 12px;
    }
  }
</style>
