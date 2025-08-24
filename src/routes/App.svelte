<script>
  let showInvitation = $state(false);

  function openInvitation() {
    showInvitation = true;
  }

  function closeInvitation() {
    showInvitation = false;
  }
</script>

<div class="min-h-screen bg-gradient-to-br from-blue-50 via-pink-50 to-blue-100 flex items-center justify-center p-4">
  <div class="max-w-md w-full">
    <div class="relative bg-white rounded-3xl shadow-2xl overflow-hidden">
      <div class="absolute inset-0 opacity-20">
        <div class="absolute top-0 left-0 w-32 h-32 bg-gradient-to-br from-blue-300 to-pink-300 rounded-full blur-xl"></div>
        <div class="absolute top-10 right-0 w-24 h-24 bg-gradient-to-br from-pink-300 to-blue-300 rounded-full blur-xl"></div>
        <div class="absolute bottom-0 left-10 w-28 h-28 bg-gradient-to-br from-blue-300 to-pink-300 rounded-full blur-xl"></div>
        <div class="absolute bottom-10 right-0 w-20 h-20 bg-gradient-to-br from-pink-300 to-blue-300 rounded-full blur-xl"></div>
      </div>

      <div class="absolute top-4 left-4 text-4xl opacity-80">🌸</div>
      <div class="absolute top-8 right-6 text-3xl opacity-80">🦋</div>
      <div class="absolute top-20 left-2 text-2xl opacity-70">🌿</div>
      <div class="absolute top-32 right-4 text-3xl opacity-80">🌺</div>
      <div class="absolute bottom-32 left-4 text-3xl opacity-80">🌹</div>
      <div class="absolute bottom-20 right-2 text-2xl opacity-70">🌿</div>
      <div class="absolute bottom-8 left-6 text-3xl opacity-80">🦋</div>
      <div class="absolute bottom-4 right-4 text-4xl opacity-80">🌸</div>

      <div class="relative z-10 p-8">
        <div class="border-4 border-gray-300 rounded-t-full rounded-b-lg p-6 bg-white/80 backdrop-blur-sm">
          <div class="text-center mb-6">
            <h1 class="text-2xl font-serif italic text-gray-800 mb-4">The Wedding Of</h1>
            
            <div class="relative mb-4">
              <div class="text-8xl font-bold text-black leading-none">
                <span class="relative z-10">S</span><span class="relative z-10 -ml-4">M</span>
              </div>
            </div>
            
            <h2 class="text-2xl font-serif text-gray-800 mb-2">Matthew & Sophia</h2>
            
            <p class="text-lg font-serif italic text-gray-600 mb-6">17 January 2026</p>
            
            <div class="mb-8">
              <p class="text-base text-gray-700 italic">Dear,</p>
              <p class="text-lg font-serif text-gray-800">Joseph</p>
            </div>
            
            <button 
              onclick={openInvitation}
              class="bg-blue-400 hover:bg-blue-500 text-white font-bold py-3 px-8 rounded-full text-lg transition-colors duration-300 shadow-lg hover:shadow-xl transform hover:scale-105"
            >
              OPEN INVITATION
            </button>
          </div>
        </div>
      </div>
    </div>

    {#if showInvitation}
      <div class="fixed inset-0 bg-black/50 flex items-center justify-center p-4 z-50" role="dialog" aria-modal="true">
        <div class="bg-white rounded-2xl p-8 max-w-lg w-full max-h-[90vh] overflow-y-auto" role="document">
          <button 
            onclick={closeInvitation}
            class="float-right text-gray-500 hover:text-gray-700 text-2xl"
          >
            ×
          </button>
          
          <div class="text-center">
            <h1 class="text-3xl font-serif italic text-gray-800 mb-6">Wedding Invitation</h1>
            
            <div class="text-6xl font-bold text-black mb-4">
              <span>S</span><span class="-ml-2">M</span>
            </div>
            
            <h2 class="text-3xl font-serif text-gray-800 mb-4">Matthew & Sophia</h2>
            
            <div class="border-t border-b border-gray-300 py-6 my-6">
              <p class="text-lg text-gray-700 mb-2">Together with our families,</p>
              <p class="text-lg text-gray-700 mb-4">we joyfully invite you to celebrate our wedding</p>
              
              <div class="text-xl font-serif text-gray-800 mb-4">
                <p>Saturday, 17th January 2026</p>
              </div>
              
              <div class="text-gray-700">
                <p class="mb-2"><strong>Ceremony:</strong> 2:00 PM</p>
                <p class="mb-2"><strong>Reception:</strong> 4:00 PM</p>
                <p class="mb-4"><strong>Venue:</strong> Garden Manor Estate</p>
              </div>
            </div>
            
            <p class="text-gray-600 italic mb-6">
              "Two souls, one heart, joined together in love's eternal art"
            </p>
            
            <div class="text-gray-700">
              <p class="mb-2">RSVP by 15th December 2025</p>
              <p class="text-sm">Contact: Matthew.Sophia.wedding@email.com</p>
            </div>
          </div>
        </div>
      </div>
    {/if}
  </div>
</div>
