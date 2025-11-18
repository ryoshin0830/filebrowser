<template>
  <div class="card floating">
    <div class="card-title">
      <h2>{{ $t("prompts.fileInfo") }}</h2>
    </div>

    <div class="card-content">
      <p v-if="selected.length > 1">
        {{ $t("prompts.filesSelected", { count: selected.length }) }}
      </p>

      <p class="break-word" v-if="selected.length < 2">
        <strong>{{ $t("prompts.displayName") }}</strong> {{ name }}
      </p>

      <p v-if="!dir || selected.length > 1">
        <strong>{{ $t("prompts.size") }}:</strong>
        <span id="content_length"></span> {{ humanSize }}
      </p>

      <div v-if="resolution">
        <strong>{{ $t("prompts.resolution") }}:</strong>
        {{ resolution.width }} x {{ resolution.height }}
      </div>

      <p v-if="selected.length < 2" :title="modTime">
        <strong>{{ $t("prompts.lastModified") }}:</strong> {{ humanTime }}
      </p>

      <template v-if="dir && selected.length === 0">
        <p>
          <strong>{{ $t("prompts.numberFiles") }}:</strong> {{ req.numFiles }}
        </p>
        <p>
          <strong>{{ $t("prompts.numberDirs") }}:</strong> {{ req.numDirs }}
        </p>
      </template>

      <template v-if="!dir">
        <p>
          <strong>MD5: </strong
          ><code
            ><a
              @click="checksum($event, 'md5')"
              @keypress.enter="checksum($event, 'md5')"
              tabindex="2"
              >{{ $t("prompts.show") }}</a
            ></code
          >
        </p>
        <p>
          <strong>SHA1: </strong
          ><code
            ><a
              @click="checksum($event, 'sha1')"
              @keypress.enter="checksum($event, 'sha1')"
              tabindex="3"
              >{{ $t("prompts.show") }}</a
            ></code
          >
        </p>
        <p>
          <strong>SHA256: </strong
          ><code
            ><a
              @click="checksum($event, 'sha256')"
              @keypress.enter="checksum($event, 'sha256')"
              tabindex="4"
              >{{ $t("prompts.show") }}</a
            ></code
          >
        </p>
        <p>
          <strong>SHA512: </strong
          ><code
            ><a
              @click="checksum($event, 'sha512')"
              @keypress.enter="checksum($event, 'sha512')"
              tabindex="5"
              >{{ $t("prompts.show") }}</a
            ></code
          >
        </p>
      </template>

      <template v-if="directLinkURL">
        <div class="direct-link">
          <p>
            <strong>{{ $t("prompts.directLink") }}:</strong>
          </p>
          <p class="break-word">
            {{ $t("prompts.directLinkHelp") }}
          </p>
          <div class="direct-link__controls">
            <input
              class="direct-link__input"
              type="text"
              :value="directLinkURL"
              readonly
              @focus="$event.target.select()"
            />
            <button
              type="button"
              class="button button--flat"
              @click="copyDirectLink"
            >
              {{ $t("buttons.copyToClipboard") }}
            </button>
            <button
              type="button"
              class="button button--raised"
              @click="openDirectLink"
            >
              {{ $t("buttons.download") }}
            </button>
          </div>
          <div class="direct-link__qr" aria-live="polite">
            <QrcodeVue
              :value="directLinkURL"
              :size="128"
              level="H"
              :aria-label="$t('prompts.directLinkQrHelp')"
            />
            <small>{{ $t("prompts.directLinkQrHelp") }}</small>
          </div>
        </div>
      </template>
    </div>

    <div class="card-action">
      <button
        id="focus-prompt"
        type="submit"
        @click="closeHovers"
        class="button button--flat"
        :aria-label="$t('buttons.ok')"
        :title="$t('buttons.ok')"
      >
        {{ $t("buttons.ok") }}
      </button>
    </div>
  </div>
</template>

<script>
import { mapActions, mapState } from "pinia";
import { useFileStore } from "@/stores/file";
import { useLayoutStore } from "@/stores/layout";
import { filesize } from "@/utils";
import dayjs from "dayjs";
import { files as api } from "@/api";
import { removePrefix } from "@/api/utils";
import { directLinkBase } from "@/utils/constants";
import { copy } from "@/utils/clipboard";
import QrcodeVue from "qrcode.vue";

export default {
	name: "info",
	components: {
		QrcodeVue,
	},
	inject: ["$showError", "$showSuccess"],
	computed: {
		...mapState(useFileStore, [
			"req",
			"selected",
			"selectedCount",
			"isListing",
		]),
    humanSize: function () {
      if (this.selectedCount === 0 || !this.isListing) {
        return filesize(this.req.size);
      }

      let sum = 0;

      for (const selected of this.selected) {
        sum += this.req.items[selected].size;
      }

      return filesize(sum);
    },
    humanTime: function () {
      if (this.selectedCount === 0) {
        return dayjs(this.req.modified).fromNow();
      }

      return dayjs(this.req.items[this.selected[0]].modified).fromNow();
    },
    modTime: function () {
      if (this.selectedCount === 0) {
        return new Date(Date.parse(this.req.modified)).toLocaleString();
      }

      return new Date(
        Date.parse(this.req.items[this.selected[0]].modified)
      ).toLocaleString();
    },
    name: function () {
      return this.selectedCount === 0
        ? this.req.name
        : this.req.items[this.selected[0]].name;
    },
    dir: function () {
      return (
        this.selectedCount > 1 ||
        (this.selectedCount === 0
          ? this.req.isDir
          : this.req.items[this.selected[0]].isDir)
      );
    },
		resolution: function () {
      if (this.selectedCount === 1) {
        const selectedItem = this.req.items[this.selected[0]];
        if (selectedItem && selectedItem.type === "image") {
          return selectedItem.resolution;
        }
      } else if (this.req && this.req.type === "image") {
        return this.req.resolution;
      }
		return null;
		},
		directLinkResource: function () {
			if (!this.req || this.dir) {
				return null;
			}

			if (this.selectedCount === 0) {
				return this.req;
			}

			if (this.selectedCount === 1) {
				return this.req.items[this.selected[0]];
			}

			return null;
		},
		sanitizedDirectLinkBase: function () {
			if (!directLinkBase) {
				return "";
			}

			return directLinkBase.replace(/\/+$/, "");
		},
		directLinkURL: function () {
			if (!this.directLinkResource || !this.sanitizedDirectLinkBase) {
				return null;
			}

			const relativePath = removePrefix(this.directLinkResource.url || "");
			if (!relativePath) {
				return null;
			}

			return `${this.sanitizedDirectLinkBase}${relativePath}`;
		},
	},
	methods: {
		...mapActions(useLayoutStore, ["closeHovers"]),
    checksum: async function (event, algo) {
      event.preventDefault();

      let link;

      if (this.selectedCount) {
        link = this.req.items[this.selected[0]].url;
      } else {
        link = this.$route.path;
      }

		try {
			const hash = await api.checksum(link, algo);
			event.target.textContent = hash;
		} catch (e) {
			this.$showError(e);
		}
		},
		copyDirectLink: function () {
			if (!this.directLinkURL) {
				return;
			}

			copy({ text: this.directLinkURL }).then(
				() => {
					this.$showSuccess(this.$t("success.linkCopied"));
				},
				() => {
					copy({ text: this.directLinkURL }, { permission: true }).then(
						() => {
							this.$showSuccess(this.$t("success.linkCopied"));
						},
						(e) => {
							this.$showError(e);
						}
					);
				}
			);
		},
		openDirectLink: function () {
			if (!this.directLinkURL) {
				return;
			}

			window.open(this.directLinkURL, "_blank", "noopener,noreferrer");
		},
	},
};
</script>

<style scoped>
.direct-link {
	margin-top: 1rem;
	padding-top: 1rem;
	border-top: 1px solid var(--v-border-color, #e0e0e0);
}

.direct-link__controls {
	display: flex;
	flex-wrap: wrap;
	gap: 0.5rem;
	align-items: center;
}

.direct-link__input {
	flex: 1 1 100%;
	padding: 0.35rem;
	border: 1px solid var(--v-border-color, #c7c7c7);
	border-radius: 4px;
	font-size: 0.9rem;
	background: #fff;
}

.direct-link__input:focus {
	outline: 2px solid var(--v-primary-color, #2979ff);
}

.direct-link__qr {
	margin-top: 0.75rem;
	display: inline-flex;
	flex-direction: column;
	align-items: center;
	gap: 0.35rem;
}
</style>
