<script setup lang="ts">
import { onLaunch } from "@dcloudio/uni-app";
import { useUserStore } from "@/stores/useUserStore";

const userStore = useUserStore();

onLaunch(() => {
  // Fire-and-forget: don't block first render on verify-token.
  // The login page's onShow will also try to restore and switchTab if needed.
  void userStore.restoreSession().then(() => {
    if (userStore.isLoggedIn) {
      uni.switchTab({ url: "/pages/workbench/index" });
    }
  });
});
</script>

<style lang="scss">
/* uni.scss is auto-imported by uni-app as global style */
</style>
